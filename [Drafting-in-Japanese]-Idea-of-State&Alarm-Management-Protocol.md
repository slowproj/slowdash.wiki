# SlowDash / SlowMesh における State and Alarm Management 仕様書

最終更新: 2026-04-08

## 1. 本仕様書の位置づけ

本書は、SlowDash / SlowMesh 全体で利用できる State と Alarm の共通仕様を定義するものである。

SlowMesh では、物理装置を扱う Frontend だけでなく、analyser、logging、notification など、あらゆる Task が message を publish / subscribe しうる。State や Alarm は特定の装置系 Task だけのための概念ではなく、Mesh 上の一般的な Task が持ちうる共通概念として定義する。

本書の目的は、個別 API の定義に依存せず、topic と JSON schema、あるいは database / table schema によって合意可能な共通の data model を整備することにある。データのフォーマットのみが全ての動きを決定する、という Data-centric な設計方針に基づく。

## 2. 設計原則

### 2.1 正本は data model である

本仕様の中核は、State、Alarm、Heartbeat、およびそれらに付随する record schema である。

PubSub topic、database table、HTTP API は、これらの record を transport / 保存する手段であり、概念の中心ではない。

### 2.2 State と Alarm は分離する

State は運転状態や稼働状態の宣言であり、Alarm は警報イベントである。両者は同一視しない。

### 2.3 State を推定しない

共通 State は Source が明示的に宣言する。StateManager が heuristics で READY、RUNNING、FAULT、WARNING などを推定してはならない。

例外として、Heartbeat timeout に基づく OFFLINE の付与のみを許す。

### 2.4 履歴は append-only を原則とする

State change および Alarm lifecycle の履歴は append-only の event log として保存する。current 状態と履歴を混同しない。

## 3. 用語定義

本章では、本仕様で用いる基本概念と識別子を定義する。

### 3.1 基本概念

**Source** とは、SlowDash / SlowMesh 上で意味のある message を publish / subscribe しうる論理 component を指す。Source は物理装置を扱う Frontend であってもよく、analyser、logging、notification、manager など任意の Task であってもよい。

**Task** は Source の基本的な実装形態である。Task の定義については 4.2 で与える。

**State** とは、Source が自身の運転状態や稼働状態を宣言するための概念である。各 Task は自身の State を能動的に発信する。StateManager はそれを受け取り管理するが、heuristics で推定してはならない（2.3参照）。

**Alarm** とは、Source が検知した異常や注意すべきイベントを報告するための概念である。State とは独立しており、任意の Task が発報できる。AlarmManager がその lifecycle を管理する。

**Heartbeat** とは、Task が定期的に送信する軽量な生存信号である。StateManager はこれを受信して各 Task の liveness を把握し、一定時間届かない場合に OFFLINE と判定する。

**ManagementCommand** とは、StateManager が Task に対して発行する死活管理のための命令である。Task の起動・停止・再起動などを指示する。ユーザが Task ごとに独自に定義するアプリケーション固有のメッセージとは明確に異なる。

### 3.2 management 用の特殊な Task

**StateManager** と **AlarmManager** は、SD 開発元が供給する Predefined な特殊 Task である。SD 本体には含まれず、Mesh 上で独立した Task として動作する。各 Task の責務の詳細は 8章・9章で定義する。

表 3.1 は、management 用の特殊な Task の役割を比較したものである。

| Task | 主な責務 | 入力 topic | 出力 |
| --- | --- | --- | --- |
| StateManager | State / liveness の管理、ManagementCommand の発行 | State、Heartbeat | current state snapshot、State history、ManagementCommand |
| AlarmManager | Alarm lifecycle の管理 | Alarm | open Alarm snapshot、Alarm history |

### 3.3 識別子

**source_id** とは、State / Alarm / Heartbeat の帰属先 Task を一意に識別する文字列である。current state・open Alarm・履歴・UI 表示はすべて source_id 単位で管理される。source_id は topic の suffix として使用されるため、英数字・`_`・`-` のみを許容し、`.` は使用禁止とする。

**serial_id** とは、一つの Task の下に複数の physical unit または sub-unit が存在する場合に、それらを識別するための文字列である。serial_id は Task 内で一意であればよい。管理上の対象は `(source_id, serial_id)` の組で表される。階層構造が必要な場合は `:` を区切り文字として用いる（例：`rack1:slot2:ch0`）。serial_id は topic には含めず payload 内で管理する。将来の UI においてこの階層ごとにまとめて表示することを想定している。

**alarm_id** とは、個々の Alarm を一意に識別する文字列である。Task が Alarm を発報した時点では付与されておらず、AlarmManager が受信後に採番して付与する。

## 4. SlowMesh の設計方針

本章では、SlowMesh の基本的な設計方針と Task の定義を述べる。

### 4.1 Data-centric な設計

SlowMesh では、component 間の接続を個別 API で定義するのではなく、topic と JSON schema、あるいは database / table schema によって合意を形成することを基本とする。データのフォーマットのみが全ての動きを決定する。

State / Alarm / Heartbeat も Mesh 上のデータであり、他の user-specific なデータと Mesh 上では同等に扱われる。ただし StateManager と AlarmManager が確実にこれらを受信できるよう、topic 名は予約語として定義する（7章参照）。

Mesh バックボーンはシステムレベルで YAML により設定する（13章参照）。Task ごとに異なるバックボーンを使うことも可能だが、それは Optional とする。

### 4.2 Task

**SlowTask**（以下 Task）は、SlowMesh 上で Standalone に動作する実行単位である。Task は Mesh 上の topic に対して publish / subscribe することで他の Task や SlowDash 本体と疎結合に連携する。

Task は現行 SlowDash の UserModule とは異なり、SD 本体のプラグインではなく独立したプロセスとして動作する。SD 本体はほぼ WebUI とインフラのみとなり、複雑なロジックは Task に分離される。データベース記録、異常検出、通知管理などはそれぞれ独立した Task として実装することが自然であり、StateManager・AlarmManager もこの原則に従い SD 本体の外で Task として動作する。

Task は複数の Mesh バックボーンに同時にアクセスできる。これを利用して、非 Mesh な外部システム（既存装置、外部 HTTP endpoint、レガシープロセス等）を Mesh に接続する Bridge 的な役割も Task として実装できる。そのような Task は外部システムと任意のプロトコルで通信しつつ、Mesh 上では通常の Task として StateRecord / AlarmRecord / Heartbeat を publish する。Bridge Task の具体的な設計は用途ごとに異なるため、本仕様のスコープには含めない。

State / Alarm / Heartbeat の送受信、および ManagementCommand の受信には、framework が提供する標準インターフェースメソッドを用いる（10章参照）。task 実装者は Mesh の低レベルな topic 名や broker 固有の API を意識せずにこれらを扱える。

### 4.3 本仕様で定義するものの全体像

本仕様では、以下の data model・Task・インターフェースを定義する。

| 分類 | 定義するもの | 参照章 |
| --- | --- | --- |
| **State 管理** | StateRecord、Heartbeat、ManagementCommand | 5章 |
| **Alarm 管理** | AlarmRecord | 6章 |
| **Data Format** | 各 record の JSON Schema と topic 命名規則 | 7章 |
| **Predefined Task** | StateManager（State / liveness 管理、ManagementCommand 発行） | 8章 |
| | AlarmManager（Alarm lifecycle 管理） | 9章 |
| **Task インターフェース** | publish_state()、publish_alarm()、publish_heartbeat()、subscribe / poll_management_command() | 10章 |
| **UI** | operator view（State 一覧、Alarm 操作、Task 操作） | 11章 |
| **履歴・DB** | State / Alarm history、管理用 DB | 12章 |
| **設定** | Mesh バックボーン・history の YAML 設定 | 13章 |

### 4.4 共通フィールド

StateRecord・AlarmRecord・Heartbeat の各 record が共通して持つフィールドを以下に定義する。各 record の個別定義（5・6章）ではこれらを参照し、繰り返し説明しない。

`timestamp` は record の時刻を表すフィールドである。Unix time（整数）とする。省略時は受信時刻を用いる。表示時に UTC の datetime に変換する。

`data` は telemetry や snapshot を保持する任意フィールドである。State の代替ではなく、state と同じ意味の情報を重複して持たせない。

| フィールド | 型 | 必須性 | 説明 |
| --- | --- | --- | --- |
| `source_id` | string | 必須 | State / Alarm / Heartbeat の帰属 Task の識別子 |
| `serial_id` | string | 任意 | Task 配下 unit の識別子。`:` 区切りで階層表現可。topic には含めず payload で管理 |
| `timestamp` | int | 任意 | Unix time。省略時は受信時刻 |
| `data` | object | 任意 | telemetry や snapshot。state の代替として重複保持しない |

## 5. State 管理モデル

### 5.1 State 一覧

すべての Source は、少なくとも以下の必須 State を送れることが望ましい。表現力向上のため、推奨 State も用意する。

State は通常の運転遷移を意識して概ね次の順で読むのが望ましい。

`OFFLINE -> DISABLED / READY -> STARTING -> RUNNING -> WARNING / TRIPPED / FAULT`

この順序は厳密な state machine を規定するものではないが、運用上の理解と UI 表示の一貫性のための推奨順序として用いる。5-state モデル（OFFLINE / DISABLED / READY / RUNNING / FAULT）を最低ラインとし、より詳細な Source では 8-state モデルを採用してよい。StateManager が自動的に決定してよい State は Heartbeat timeout に基づく OFFLINE のみとする。

| State | 区分 | 推奨順序 | 意味 | 備考 |
| --- | --- | --- | --- | --- |
| `OFFLINE` | 必須 | 1 | 通信断、無応答、状態不明 | Heartbeat timeout 等による例外的自動判定を許す |
| `DISABLED` | 必須 | 2 | 意図的に停止、保守中 | 運用上の停止状態 |
| `READY` | 必須 | 3 | 起動可能な待機状態 | 実行前の待機 |
| `STARTING` | 推奨 | 4 | 起動・初期化中 | より詳細な Source 向け |
| `RUNNING` | 必須 | 5 | 通常運転中 | 基本の稼働状態 |
| `WARNING` | 推奨 | 6 | 運転継続可能だが注意が必要 | RUNNING からの軽微な逸脱 |
| `TRIPPED` | 推奨 | 7 | 保護動作により遮断済み | interlock / protection 後の状態表現に有用 |
| `FAULT` | 必須 | 8 | 異常状態 | 調査や操作を要する終端寄りの状態 |

### 5.2 StateRecord

State を表す共通データモデルを StateRecord とする。共通フィールド（`source_id`、`serial_id`、`timestamp`、`data`）の定義は 4.4 参照。StateRecord 固有のフィールドは `state` と `raw_state` である。

| フィールド | 型 | 必須性 | 説明 |
| --- | --- | --- | --- |
| `source_id` | string | 必須 | State の帰属先 Source の識別子（4.4参照） |
| `serial_id` | string | 任意 | Source 配下 unit の識別子（4.4参照） |
| `timestamp` | int | 任意 | 状態の時刻（4.4参照） |
| `state` | string | 必須 | 共通 State 値（`OFFLINE`、`READY`、`RUNNING`、`FAULT` 等） |
| `raw_state` | string | 任意 | Source 固有の元状態名。共通処理では用いず補助情報として扱う |
| `data` | object | 任意 | telemetry や snapshot。state の代替としては用いない（4.4参照） |

### 5.3 Heartbeat

Heartbeat は Task の liveness を確認するための軽量信号であり、StateRecord とは独立して扱う。Heartbeat はログしない。`last_seen` の更新のみに用い、ログ対象は State の変化のみとする。

Heartbeat のフィールドは到達確認に必要な最小限とする。

| フィールド | 型 | 必須性 | 説明 |
| --- | --- | --- | --- |
| `source_id` | string | 必須 | Heartbeat の帰属先 Source の識別子 |
| `serial_id` | string | 任意 | Source 配下 unit の識別子（4.4参照） |
| `timestamp` | int | 任意 | 送出時刻（4.4参照） |

### 5.4 OFFLINE 判定と liveness

`last_seen + grace_seconds < now` の場合、StateManager は対象 Source を OFFLINE とみなしてよい。`last_seen` の更新源は Heartbeat に限らず、StateRecord の到達も用いてよい。

一部の Task は詳細な State を持たず、liveness 管理と Alarm のみを持ってよい（heartbeat_only）。この場合、StateManager は詳細な state machine を前提としない。

### 5.5 Heartbeat の送出方式

Task の Heartbeat 送出方式は、自動送出と手動送出の二通りを許容する。

| 方式 | 主体 | 説明 | 想定用途 |
| --- | --- | --- | --- |
| auto heartbeat | framework | Task の実行中に framework が background で送出する | 標準的な Task |
| manual heartbeat | task 実装 | `publish_heartbeat()` を task 側が明示的に呼ぶ | 独自ループや送出タイミングを制御したい Task |

### 5.6 ManagementCommand

ManagementCommand とは、StateManager が Task に対して発行する死活管理および State 操作のための命令である。UI からオペレータが特定の Task を停止・再起動するといった操作も、StateManager を経由してこの command として発行される。

```
UI → StateManager → mgmt.command.{source_id} topic → 対象 Task
```

ManagementCommand は StateManager のみが発行できる。ユーザが Task ごとに任意に定義するアプリケーション固有のメッセージとは明確に異なり、本仕様で定める予約済みの操作種別のみを扱う。

| command | 意味 | 備考 |
| --- | --- | --- |
| `start` | Task の起動を指示する | |
| `stop` | Task の停止を指示する | |
| `restart` | Task の再起動を指示する | |
| `health_check` | Task の応答確認を要求する | Task は現在の State を publish して応答する |

Task は受信した command の `command` フィールドを確認し、対応する処理を実行する。認識できない command は無視してよい。

ManagementCommand の JSON フォーマットは 7.4 で定義する。Task 側での受信方法は 10.4・10.5 で定義する。

## 6. Alarm モデル

### 6.1 Alarm level と lifecycle

Alarm は特定の物理装置系 Frontend のためだけの概念ではなく、任意の Source が発報してよい一般的な警報モデルである。

`level` は以下の固定列挙とする。

| level | 意味 | 想定用途 |
| --- | --- | --- |
| `info` | 情報通知 | 軽微な通知、監視情報 |
| `warning` | 注意が必要 | 継続監視が必要な異常兆候 |
| `error` | 明確な異常 | 操作または調査が必要 |
| `critical` | 重大異常 | 早急な対応を要する |

Alarm lifecycle は少なくとも `open -> acknowledged -> close` に相当する遷移を持つ。`masked` と `solved` は将来の本格運用を想定し、初期実装では未対応でもよいが、概念としては正式に認める。

| lifecycle | 意味 | 備考 |
| --- | --- | --- |
| `open` | 発報中 | 新規または継続中の Alarm |
| `acknowledged` | 認識済み | 異常解消ではない |
| `masked` | 一時抑止 | 将来の本格運用も想定 |
| `solved` | 原因解消済み | close 前の中間状態としても用いうる |
| `closed` | クローズ済み | lifecycle の終状態 |

### 6.2 AlarmRecord

Alarm を表す共通データモデルを AlarmRecord とする。共通フィールド（`source_id`、`serial_id`、`timestamp`、`data`）の定義は 4.4 参照。AlarmRecord 固有のフィールドは `alarm_id`、`level`、`summary`、`lifecycle`、`detail` である。

| フィールド | 型 | 必須性 | 説明 |
| --- | --- | --- | --- |
| `source_id` | string | 必須 | Alarm の帰属先 Source の識別子（4.4参照） |
| `serial_id` | string | 任意 | Source 配下 unit の識別子（4.4参照） |
| `timestamp` | int | 任意 | Alarm 発生の時刻（4.4参照） |
| `alarm_id` | string | AlarmManager が付与 | Alarm の一意識別子。Source 発報時は省略し、AlarmManager が採番して付与する |
| `level` | string | 必須 | Alarm の深刻度（`info`、`warning`、`error`、`critical`） |
| `summary` | string | 必須 | Alarm の要約テキスト。UI の一覧表示に用いる |
| `lifecycle` | string | 必須 | Alarm の現在状態（`open`、`acknowledged`、`masked`、`solved`、`closed`） |
| `detail` | string | 任意 | Alarm の詳細説明。summary より詳しい情報を記載する |
| `data` | object | 任意 | telemetry や診断情報（4.4参照） |

## 7. Data Format と Topic 設計

### 7.1 StateRecord JSON

JSON Schema による定義を正式仕様とし、注釈付き JSON 例を参考として併記する。

```json
{
  "type": "object",
  "required": ["source_id", "state"],
  "properties": {
    "source_id":  { "type": "string" },
    "serial_id":  { "type": "string" },
    "timestamp":  { "type": "integer" },
    "state":      { "type": "string", "enum": ["OFFLINE", "DISABLED", "READY", "STARTING", "RUNNING", "WARNING", "TRIPPED", "FAULT"] },
    "raw_state":  { "type": "string" },
    "data":       { "type": "object" }
  },
  "additionalProperties": false
}
```

注釈付き JSON 例：

```json
{
  "source_id":  "frontend_01",     // 必須: Source の識別子
  "serial_id":  "ch0",             // 任意: unit 識別子
  "timestamp":  1712500000,        // 任意: Unix time
  "state":      "RUNNING",         // 必須: 共通 State 値
  "raw_state":  "OP_NORMAL",       // 任意: Source 固有状態名
  "data":       { "temp_c": 24.1 } // 任意: telemetry
}
```

### 7.2 AlarmRecord JSON

```json
{
  "type": "object",
  "required": ["source_id", "level", "summary", "lifecycle"],
  "properties": {
    "source_id":  { "type": "string" },
    "serial_id":  { "type": "string" },
    "timestamp":  { "type": "integer" },
    "alarm_id":   { "type": "string" },
    "level":      { "type": "string", "enum": ["info", "warning", "error", "critical"] },
    "summary":    { "type": "string" },
    "lifecycle":  { "type": "string", "enum": ["open", "acknowledged", "masked", "solved", "closed"] },
    "detail":     { "type": "string" },
    "data":       { "type": "object" }
  },
  "additionalProperties": false
}
```

注釈付き JSON 例：

```json
{
  "source_id":  "frontend_01",             // 必須: Source の識別子
  "serial_id":  "ch0",                     // 任意: unit 識別子
  "timestamp":  1712500100,               // 任意: Unix time
  "alarm_id":   "alrt-0042",              // AlarmManager が採番して付与
  "level":      "error",                   // 必須: 深刻度
  "summary":    "温度センサー異常",          // 必須: 要約テキスト
  "lifecycle":  "open",                    // 必須: lifecycle 状態
  "detail":     "RTD1 読み値が上限を超過", // 任意: 詳細説明
  "data":       { "value": 102.3, "limit": 100.0 } // 任意: 診断情報
}
```

### 7.3 Heartbeat JSON

7.1 で定義した Heartbeat の JSON Schema を示す。

```json
{
  "type": "object",
  "required": ["source_id"],
  "properties": {
    "source_id": { "type": "string" },
    "serial_id": { "type": "string" },
    "timestamp": { "type": "integer" }
  },
  "additionalProperties": false
}
```

注釈付き JSON 例：

```json
{
  "source_id": "frontend_01", // 必須: Source の識別子
  "serial_id": "ch0",         // 任意: unit 識別子
  "timestamp": 1712500200     // 任意: Unix time
}
```

### 7.4 ManagementCommand JSON

ManagementCommand の概念・発行元・操作種別（死活管理系）は 5.3 で定義した。本節ではそのJSONフォーマットを定義する。AlarmManagerへのAlarm lifecycle操作もcommand topicを経由し、同じフォーマットを用いる。

| フィールド | 型 | 必須性 | 説明 |
| --- | --- | --- | --- |
| `command` | string | 必須 | 操作種別（5.3および下表参照） |
| `source_id` | string | 必須 | 対象 Task の識別子 |
| `serial_id` | string | 任意 | 対象 unit の識別子 |
| `timestamp` | int | 任意 | 発行時刻（Unix time）。省略時は受信時刻を用いる |
| `issued_by` | string | 任意 | 発行元。現時点では `null` 可。将来の operator 管理に備えてフィールドとして予約する |
| `alarm_id` | string | Alarm 操作時は必須 | 対象 Alarm の識別子 |

Alarm lifecycle 操作の command 種別を以下に示す。

| command | 意味 | 備考 |
| --- | --- | --- |
| `acknowledge` | 指定 Alarm を acknowledged 状態に遷移させる | `alarm_id` が必要 |
| `close` | 指定 Alarm を closed 状態に遷移させる | `alarm_id` が必要 |
| `mask` | 指定 Alarm を masked 状態に遷移させる | `alarm_id` が必要 |
| `solve` | 指定 Alarm を solved 状態に遷移させる | `alarm_id` が必要 |

注釈付き JSON 例（死活管理）：

```json
{
  "command":   "stop",
  "source_id": "frontend_01",
  "timestamp": 1712500300,
  "issued_by": null
}
```

注釈付き JSON 例（Alarm 操作）：

```json
{
  "command":   "acknowledge",
  "source_id": "frontend_01",
  "timestamp": 1712500400,
  "issued_by": null,
  "alarm_id":  "alrt-0042"
}
```

### 7.5 topic 命名規則

Mesh 上の topic 名は `{topic_prefix}.{type}.{source_id}` の形式とする。`topic_prefix` は deployment 設定で与える（13章 `management.topic_prefix` 参照）。topic の区切り文字は `.` のみとする。

serial_id は topic には含めない。バックボーンごとに使用可能な文字や区切り文字の制約が異なるため、serial_id のような任意の文字列を topic に埋め込むことは避ける。serial_id は payload（record 内のフィールド）で管理し、受信側が `serial_id` フィールドで振り分ける。

`source_id` を suffix に含めることで、StateManager・AlarmManager 以外が特定 Task の State や Alarm を選択的に subscribe できる。ManagementCommand については送信先 Task が明示されるため、全 Task が自分宛かどうかを判定する必要がなくなる。

| topic 形式 | 例（prefix = `mgmt`、source_id = `frontend_01`） | 用途 |
| --- | --- | --- |
| `{prefix}.state.{source_id}` | `mgmt.state.frontend_01` | StateRecord の publish |
| `{prefix}.alarm.{source_id}` | `mgmt.alarm.frontend_01` | AlarmRecord の publish |
| `{prefix}.heartbeat.{source_id}` | `mgmt.heartbeat.frontend_01` | Heartbeat の publish |
| `{prefix}.command.{source_id}` | `mgmt.command.frontend_01` | ManagementCommand の送信（受信側 = 対象 Task） |

StateManager および AlarmManager は `{prefix}.state.>`・`{prefix}.alarm.>`・`{prefix}.heartbeat.>` のようにワイルドカードで全 Task を subscribe する。

`mgmt` prefix は user-specific な topic と競合しないよう選んでいる。deployment によっては `mgmt` をより具体的な名前（例：`myexp.mgmt`）に変えてよいが、Predefined Task が subscribe する topic 内では一貫した prefix を用いなければならない。

## 8. StateManager

### 8.1 基本責務

StateManager は、State message および heartbeat を subscribe し、各 Source の current state と liveness を管理する特殊 Task である。OFFLINE 判定、current state の構築、State history の保存を担う。

また、5.3 で定義した ManagementCommand を発行する唯一の主体であり、`mgmt.command.{source_id}` topic へ publish する。UI からのオペレータ操作（Task の停止・再起動等）もここを経由する。Task 側での受信方法は 10.4・10.5 参照。

### 8.2 current state の保持

StateManager は、`(source_id, serial_id)` ごとに current state を保持してよい。

### 8.3 State を推定しない

StateManager は READY、RUNNING、FAULT、WARNING、STARTING、DISABLED、TRIPPED を heuristics で推定してはならない。heartbeat または StateRecord の timeout による OFFLINE 判定のみ自動的に付与してよい。

## 9. AlarmManager

### 9.1 基本責務

AlarmManager は、Alarm message を subscribe / 受信し、Alarm lifecycle を管理する特殊 Task である。

### 9.2 alarm\_id の採番

新しい Alarm を生成した場合、AlarmManager は一意な `alarm_id` を付与する。

### 9.3 duplicate suppression

同一 `(source_id, serial_id)` に対して、内容が実質的に同一の open Alarm が短時間に連続して到着した場合、AlarmManager はそれを重複として新規生成せず、既存の open Alarm を再利用してよい。

### 9.4 lifecycle の管理

AlarmManager は、open Alarm の current 状態を保持し、`acknowledged`、`masked`、`solved`、`closed` などへの遷移を管理してよい。

## 10. Task の標準インターフェース

本章では、Task が StateManager・AlarmManager などの Predefined Task と連携するための標準インターフェースメソッドを定義する。

Task 実装者は、Mesh の低レベルな topic 名・payload 形式・broker 固有の API を意識することなく、これらのメソッドと本仕様で定義した StateRecord・AlarmRecord・Heartbeat・ManagementCommand オブジェクトを使うことで、Predefined Task との通信フォーマットを自動的に満たすことができる。

`publish_*()` メソッドが publish する record の `source_id` は、framework が Task の登録情報で強制的に上書きする。Task は自身の `source_id` 以外を発信できない（なりすまし防止）。

ユーザが Task ごとに独自に定義するアプリケーション固有の通信（センサーデータの配信、制御コマンド等）はこれらのメソッドとは無関係であり、Task が自由に実装してよい。

### 10.1 publish_state()

```python
publish_state(state: StateRecord) -> None
```

StateRecord を Mesh 上の State topic に publish する。StateManager がこれを受信して current state を更新する。Task は状態が変化したタイミングで呼び出す。

record の `source_id` は framework が Task の登録情報で強制的に上書きする。なりすまし防止のため、Task は自身の `source_id` 以外を発信できない。

### 10.2 publish_alarm()

```python
publish_alarm(alarm: AlarmRecord) -> None
```

AlarmRecord を Mesh 上の Alarm topic に publish する。AlarmManager がこれを受信して lifecycle を管理する。`lifecycle` フィールドに `open` を指定して新規発報し、以降の lifecycle 遷移も同メソッドで送信する。

record の `source_id` は framework が Task の登録情報で強制的に上書きする。

### 10.3 publish_heartbeat()

```python
publish_heartbeat() -> None
```

Heartbeat を Mesh 上の heartbeat topic に publish する。`source_id`・`timestamp` は framework が Task の登録情報と現在時刻から自動的に設定する。

送出方式は二通りを許容する。

- **auto heartbeat**: framework が Task の実行中に background で自動送出する。標準的な Task ではこちらを用いる。
- **manual heartbeat**: 実装側が `publish_heartbeat()` を明示的に呼ぶ。独自の制御ループを持ち heartbeat の周期を自分で制御したい場合に用いる。

いずれの方式を採る場合でも、auto / manual の切り替えは YAML 設定の `manual_heartbeat` フラグで制御する（13章 `management.manual_heartbeat` 参照）。

### 10.4 subscribe_management_command()

```python
subscribe_management_command(handler) -> None
```

StateManager から発行される management command を callback 型で受信するメソッドである。handler を登録しておき、Mesh 上の command topic に command が到着したときに framework が非同期に handler を呼び出す。

受信する command の内容は 7.4 で定義した ManagementCommand に限定される。ユーザが Task ごとに定義するアプリケーション固有のメッセージはこのメソッドでは受信しない。

### 10.5 poll_management_command()

```python
poll_management_command(timeout: float | None = None) -> dict | None
```

StateManager から発行される management command を polling 型で受信するメソッドである。task 実装が自らの制御ループの都合に合わせて command を取り出したい場合に用いる。timeout の解釈や内部待機方式は backend 実装に依存してよい。command が存在しない場合は `None` を返す。

受信する command の内容は `subscribe_management_command()` と同様に 7.4 で定義した ManagementCommand に限定される。

### 10.6 ManagementCommand の処理指針

Task は受信した command の `command` フィールドを確認し、対応する処理を実行する。認識できない command は無視してよい。`health_check` に対しては、少なくとも現在の State を publish することで応答することが望ましい。

Alarm 操作（`acknowledge`、`close`、`mask`、`solve`）を受信した場合、Task 自身が Alarm の lifecycle を管理しているケースでは、対応する AlarmRecord を publish して AlarmManager に通知する。

## 11. UI と operator view

### 11.1 基本方針

UI は、各 Source / serial ごとの current State、open Alarm、`last_seen`、および liveness を一覧的に把握できることを目的とする。

### 11.2 一覧表示

表 11.1 は、UI が表示すべき主要項目を整理したものである。

| 項目 | 内容 | 必須性 |
| --- | --- | --- |
| Source 表示名 | `source_id` または label | 必須 |
| unit 表示名 | `serial_id` または serial label（階層表示対応予定） | 任意 |
| current state | 共通 state | 必須 |
| raw state | Source 固有 state | 任意 |
| `last_seen` | liveness の最終観測時刻 | 必須 |
| open Alarm 件数 | 現在 open な Alarm 数 | 必須 |
| 代表 Alarm | 最も重要な Alarm の level と要約 | 必須 |

### 11.3 Alarm 詳細表示

UI は個別の Alarm に対して詳細情報を表示できることが望ましい。表示対象は少なくとも `alarm_id`、`level`、`summary`、`detail`、`timestamp`、`lifecycle` を含む。

### 11.4 Alarm 操作

UI は既存 Alarm に対する acknowledge、mask、solve、close の操作を将来的に提供してよい。初期実装では acknowledge および close を最低限としてよい。これらの操作は StateManager を経由して management command として発行される（5.3・7.4参照）。

### 11.5 Task の State 操作

UI はオペレータが特定の Task に対して起動・停止・再起動などの操作を行えることが望ましい。これらの操作は StateManager を経由して management command として発行される（5.3参照）。

初期実装では stop および restart を最低限としてよい。

## 12. 履歴保存

### 12.1 基本方針

State および Alarm の履歴は current 状態とは別に保存する。履歴は append-only の event log とし、既存 record の書き換えは行わない。

heartbeat そのものは通常は保存しない。liveness の観測結果（`last_seen`）のみを current state の一部として保持する。ただし OFFLINE への遷移イベントは State history として保存してよい。

### 12.2 text backend

履歴は標準動作として project directory 配下のテキストファイルへ保存する。State history と Alarm history は別ファイルとして保存する。既定のパス形式は以下とする。

- `logs/YYYYMM/state_YYYYMMDD.log`
- `logs/YYYYMM/alarm_YYYYMMDD.log`

### 12.3 SQL backend

必要に応じて SQL database への保存を併用できる。text file 保存は SQL の有無にかかわらず常に行う。DB URI は以下の形式を許可する。

- `mysql://user:password@host:port/db_name`
- `postgresql://user:password@host:port/db_name`

table 名は DB URI には含めず、設定側で個別に与える。規定値はそれぞれ `state_history` および `alarm_history` とする。

| backend | 保存先 | 位置づけ |
| --- | --- | --- |
| text backend | project directory 配下の log file | 標準動作 |
| SQL backend | MySQL / PostgreSQL 等 | 追加の検索性や集計性が必要な場合に併用 |

### 12.4 State history、Alarm history、Command history

State history は、条件に合致する State change event を永続化するための仕組みである。すべての State 更新を無条件に保存する必要はなく、運用上意味のある状態のみを閾値付きで選択的に保存してよい。OFFLINE は heartbeat timeout により付与される例外状態であるため、通常の severity 順序とは別に保存可否を制御してよい。

Alarm history は Alarm の lifecycle event を保存するための仕組みである。既存の open event を後から書き換えるのではなく、acknowledged / masked / solved / closed が発生した時点で、その `alarm_id` を参照する新しい lifecycle event を追記する。

Command history は StateManager が発行した ManagementCommand を保存するための仕組みである。いつ・誰が・どの Task に・何を命令したかを記録し、運用上の監査証跡として機能する。格納内容は 7.4 で定義した ManagementCommand record そのものであり、`issued_by` フィールドによって発行元を記録する。

### 12.5 管理用 DB

StateManager、AlarmManager などの management Task が使用する DB は、ユーザが Data source として自由に使用する DB とは別に確保することが望ましい。この管理用 DB はユーザに対して原則として非公開とし、SD の management 機能専用とする。ただし、必要であればユーザが Data source として参照することを妨げない。

管理用 DB で使用する table の種別・名前・フォーマットは、StateManager / AlarmManager の実装において明示的に定義する。最低限必要な table を以下に示す。

| table | 用途 | 主な格納内容 |
| --- | --- | --- |
| `state_current` | 各 Source の current state | `source_id`、`serial_id`、`state`、`last_seen` 等 |
| `state_history` | State change event の履歴 | StateRecord の append-only log |
| `alarm_current` | 現在 open な Alarm 一覧 | AlarmRecord の current snapshot |
| `alarm_history` | Alarm lifecycle event の履歴 | AlarmRecord の append-only log |
| `command_history` | ManagementCommand の発行履歴 | `timestamp`、`command`、`source_id`、`serial_id`、`issued_by` の append-only log |

将来、Task の数が増大した場合、YAML による全 Task の管理は困難になることが予想される。Task の登録・設定管理も DB に移行することが望ましい。その設計は別仕様として定義する。

## 13. Mesh 設定と YAML

本章では、deployment 設定として用いる YAML schema を定義する。

### 13.1 record の正本

本仕様の正本は StateRecord / AlarmRecord / Heartbeat の schema にある。HTTP API、PubSub topic、database table は、それらの record を運ぶ transport / storage である。

### 13.2 YAML 設定

#### 13.2.1 management 設定

Mesh バックボーン自体の設定（broker の種別・接続先等）は SlowMesh のシステムレベル設定に委ねる。本仕様が定義するのは、management topic の prefix と heartbeat の送出方式のみである。

| 項目 | 型 | 必須性 | 意味 |
| --- | --- | --- | --- |
| `management.topic_prefix` | string | 必須 | management topic の共通 prefix（例：`mgmt`） |
| `management.manual_heartbeat` | bool | 任意 | `true` のとき manual heartbeat を使用。省略時は `false`（auto） |

#### 13.2.2 history 設定

| 項目 | 型 | 必須性 | 意味 |
| --- | --- | --- | --- |
| `history` | mapping | 任意 | 履歴保存設定全体 |
| `history.text` | mapping | 任意 | text backend 設定 |
| `history.text.enabled` | bool | 任意 | text backend を使うか |
| `history.text.base_dir` | string | 任意 | text log の基底 directory。規定値は `logs` |
| `history.sql` | mapping | 任意 | SQL backend 設定 |
| `history.sql.enabled` | bool | 任意 | SQL backend を使うか |
| `history.sql.uri` | string | 条件付き必須 | SQL backend 接続 URI |
| `history.state_table` | string | 任意 | State history の table 名。規定値は `state_history` |
| `history.alarm_table` | string | 任意 | Alarm history の table 名。規定値は `alarm_history` |
| `history.command_table` | string | 任意 | Command history の table 名。規定値は `command_history` |

#### 13.2.3 設定例

```yaml
management:
  topic_prefix: mgmt
  manual_heartbeat: false

history:
  text:
    enabled: true
    base_dir: logs
  sql:
    enabled: true
    uri: postgresql://user:password@dbhost:5432/slowdash
  state_table: state_history
  alarm_table: alarm_history
  command_table: command_history
```

framework 実装は起動時に `management.topic_prefix` の存在を検証し、不足や型不一致がある場合は明示的な configuration error として報告しなければならない。`history` セクションが与えられた場合は、その内部整合も同様に検証しなければならない。

## 14. 仕様上の要点

本仕様において特に重要なのは、Data-centric な設計に基づき topic と JSON schema がすべての動きを決定すること、State と Alarm を分離して扱うこと、OFFLINE を heartbeat timeout によって例外的に扱うこと、`serial_id` により階層的な unit 管理ができること、Alarm の重複抑止と append-only の履歴保存を備えること、そして管理用 DB をユーザ用 DB と分離することである。

また、UI は各 Task に対する current State と open Alarm を一覧的に把握できることを基本要件とする。

| 論点 | 本仕様での立場 |
| --- | --- |
| 設計の基本方針 | Data-centric。topic と JSON schema がすべてを決定する |
| State と Alarm の関係 | 明確に分離する |
| OFFLINE 判定 | `last_seen` に基づく例外的自動付与を許す |
| heartbeat | StateRecord とは独立の軽量 Heartbeat として扱う。ログしない。auto / manual の両方式を許容する |
| Task の位置づけ | SD 本体外で Standalone に動作。StateManager / AlarmManager も Task |
| serial_id の階層 | `:` 区切りで階層表現。topic には含めず payload で管理 |
| 履歴保存 | append-only を原則とする |
| 管理用 DB | ユーザ用 DB と分離し、management Task 専用とする |
| backend | text backend を標準とし、SQL backend を併用可能とする |
| Task 管理 | 将来的には DB による管理への移行を想定する |

## 15. おわりに

本仕様書は、SlowDash / SlowMesh 全体で利用できる State and Alarm Management の共通仕様を定義するものである。

ここで重要なのは、物理装置系 Task だけでなく、analyser、manager、notification などを含むあらゆる Task が、共通の State / Alarm モデルを Mesh 上のデータとして利用できるようにすることである。

そのため、本仕様では以下の三層を明確に区別する。

- record / schema の層（本仕様の正本）
- Mesh / Task / transport の層
- UI / viewer / operator interface の層

この整理により、Data-centric な設計原則のもと、分散した Task 群と SlowDash WebUI が疎結合に協調できる共通基盤を与える。
