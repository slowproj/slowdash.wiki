# SlowDash "Mamquam" リリースノート

この文書は，前回の "Stawamus"（2605）から "Mamquam" への変更点と，既存のプロジェクトを移行するための手順をまとめたものです．

各機能の詳細は，現バージョンの文書を参照してください．

- [Scripting](https://slowproj.github.io/slowdash/Scripting_JP.html): SlowTask スクリプトの書き方（旧 Controls Script を置き換え）
- [SlowMesh](https://slowproj.github.io/slowdash/Mesh_JP.html): SlowMesh と SlowTask の仕組み
- [Panels](https://slowproj.github.io/slowdash/Panels.html#html-form): HTML フォームパネル

Stawamus に戻れるようにするために，Mamquam マージ直前の Stawamus に `261129` のタグがつけてあり，また，そこから `stawamus` ブランチが分岐しています．

# 概要

最大の変更は，SlowTask の実行モデルです．

- **SlowTask はサーバーのスレッドではなく，独立したプロセスとして実行されるようになりました**
  - 終了時に完全にクリーンアップされる
  - タスクごとに独立して開始・停止できる
  - サーバーとは独立に起動したり，リモートホスト上で実行したりできる
- **タスク間通信の仕組みとして SlowMesh が導入されました**
  - PubSub，RPC，Registry（キー・バリューストア）
  - ログ，コンソール（標準入出力），ハートビートも SlowMesh 上で送られる
- **Web フォームの値が同期・保存されるようになりました**
  - 同じフォームを表示しているすべてのブラウザで，入力値が即時に同期される
  - フォームの値はサーバーの再起動後も復元される

このため，**既存の SlowTask スクリプトと HTML フォームには修正が必要な場合があります**．
以下の「移行の手順」を上から順に確認してください．

また，ブラウザへのデータのストリーミングが SSE になったため，同じ SlowDash のページを複数のタブで開くと，ブラウザの同時接続数の制限にかかって "No Server Response" などと表示される場合があります．
これは，リバースプロキシなどを介してブラウザとの接続を HTTP/2 にすることで回避できます（「5. リバースプロキシ」を参照）．


# 移行の手順

## 1. 動作環境とインストール

#### Python 3.11 以上が必要になりました
以前は 3.10 以上でした．
SlowDash は，サポート期間が終了（EOL）していない Python を要求する方針で，今回の変更は 3.10 の EOL（2026年10月）に伴うものです．
Ubuntu 22.04 の標準の Python は 3.10，RHEL 9 系は 3.9 なので，これらの環境では新しい Python を用意する必要があります．

#### 更新の手順
Stawamus から Mamquam へは，後方互換性を壊す変更がいくつかあります．
更新の際は，既存の SlowDash をリネームして保存してから，新しくインストールをする方が安全です．
問題が生じた場合は，`source PATH/TO/SLOWDASH_TO_USE/bin/slowdash-bashrc` をするだけで使用する SlowDash バージョンを切り替えられます．
リネームした既存の SlowDash では，インストール先のパスを更新するために `make` をやり直してください（これをしないと，旧版の設定が新しくインストールした方を指したままになります）．
```console
$ cd PATH/TO/SLOWDASH/..
$ mv slowdash slowdash_Stawamus
$ (cd slowdash_Stawamus && make && cd ..)   # 旧版を実行可能に維持
$ git clone https://github.com/slowproj/slowdash
$ cd slowdash
$ make
$ source bin/slowdash-bashrc
```

既存の SlowDash を更新する場合は，通常の更新手順どおり，`make update` を実行してください．
```console
$ cd PATH/TO/SLOWDASH
$ make update
```
手動で `git pull` する場合は，必ず `--recurse-submodules` を付けてください（`git pull --recurse-submodules` の後に `make`）．
これを忘れると異なるバージョンのソースが混ざり，問題が起きたときの原因の特定がとても難しくなります．

`make` は Python のバージョンを確認し，3.11 より古い場合はエラーになります．
システムの Python が古い場合は，pyenv などで新しい Python を用意してください（文書の [Related Tools](https://slowproj.github.io/slowdash/RelatedTools_JP.html) の節を参照）．
以前の Python で作った venv が残っていて問題が起きる場合は，`venv` ディレクトリを削除してから `make` をやり直してください．

`slowdash` コマンドは，エイリアスではなく `PATH` 上のコマンドになりました．
`.bashrc` に書いた `source PATH/TO/SLOWDASH/bin/slowdash-bashrc` はそのままで使えます（古いエイリアスは自動で解除されます）．
新しく `slowdash-task` コマンドも追加されています．

#### `slowdash` コマンドの起動方法
引数なしで `slowdash` を実行すると，ポート 18881 で Web サーバーが起動するようになりました．
以前は `--port` を指定しない場合はコマンドラインモードでしたが，現在は `slowdash COMMAND` のように API コマンドを与えた場合だけがコマンドラインモードになります．

#### Docker
Docker イメージのベースは Python 3.13 になりました．
コンテナ内から SlowTask を起動できるようになっています．


## 2. SlowTask スクリプト

#### 実行モデルの変更
以前は，SlowTask はサーバープロセス内のスレッドで実行されていました．
現在は，それぞれのタスクが独立したプロセスとして，**シングルスレッドの非同期（async）処理**で実行されます．
このため，スクリプトの中でブロックする処理を行うと，そのタスクのすべての処理（外部からの関数呼び出し，ハートビートなど）が止まります．

- `time.sleep()` や `ctrl.sleep()` の代わりに，`await ctrl.aio_sleep()` または `await asyncio.sleep()` を使う
- `device.wait()` の代わりに，`await device.aio_wait(timeout=...)` を使う
  - async 版がないブロッキング処理は，`await asyncio.to_thread(func, ...)` で別スレッドに逃がす
- ループは，自分で `while` ループを書く代わりに `@tasklet.loop(interval)` を使う

#### ControlNode の暗黙の `get()` / `set()` の廃止
ControlNode の演算子や型変換による暗黙の `get()` / `set()` はすべて削除されました．
常に `get()` / `set()`（または `aio_get()` / `aio_set()`）を明示的に呼んでください．

```python
# 以前
Vout <= 10
Vout(10)
v = float(V)
print(V)
if V == 1: ...

# 現在
Vout.set(10)
v = V.get()
print(V.get())
if V.get() == 1: ...
```

**特に注意**: 比較 (`==`, `!=`) や真偽値評価 (`if node:`) もノードの値ではなくオブジェクトとして評価されるようになったため，修正しなくてもエラーにならずに，条件判定が黙って変わります．
`if node == 1:` は常に False，`if node:` は常に True になります．

#### `ctrl.export()` から `ctrl.expose()` への変更
変数などをブラウザに公開する `ctrl.export(obj, name)` は削除されました．
代わりに `ctrl.expose(name, obj)` を使ってください（引数の順序が逆になっています）．
`ctrl.expose()` は，`@tasklet.initialize()` の関数の中かそれ以降で呼ぶか，事前に `ctrl.bind_tasklet(tasklet)` を呼んでおく必要があります．

```python
# 以前
ctrl.export(V0, 'V0')

# 現在
@tasklet.initialize()
async def initialize():
    ctrl.expose('V0', V0)
```

dataclass，dict，SlowPy のデータ要素（ヒストグラムなど）も公開できるようになりました．

#### 外部から呼ばれる関数の実行時間
外部（ブラウザなど）から呼ばれる関数は，デフォルトでは呼ばれた時点で実行され，呼び出し側は終了を待ちます（タイムアウトはデフォルトで 5 秒）．
以前は，関数は別スレッドで実行されていたため，時間のかかる処理を関数の中に直接書くことができましたが，現在は関数の実行中はタスク全体が止まります．
**関数はすぐに（目安として 1 秒以内に）戻るようにしてください．**

時間のかかる処理には，以下のいずれかを使います．
詳しくは Scripting の「エクスポート関数の実行時間」の節を参照してください．

- ステートマシンを作り，関数では状態を変えるだけにして，処理は `@tasklet.loop()` で行う
- `@tasklet.mesh.export(concurrency='single')` などを指定して，関数をバックグラウンドで実行する
- ランピングや PID などの，スレッドや async タスクを持つ SlowPy のノードを使う

#### Tasklet を使わない従来形式のスクリプト
`Tasklet` を使わない従来形式のスクリプトも，互換モードで動作します．
`_initialize(params)`，`_finalize()`，`_run()`，`_loop()`，`_get_html()`，`_get_layout()` が認識され，名前が `_` で始まらない関数は外部から呼べる関数として公開されます．
ただし，次の点が以前と異なります．

- `_loop()` は async 関数にしてください．通常の関数の場合は，警告が出て，呼び出しの間に 0.1 秒の待ちが入ります．
- `_run()` は async 関数にしてください．通常の関数の場合は，他の関数が呼ばれなくなります．
- `_halt()` は呼ばれません．タスクの停止時には，実行中の `_run()` や `_loop()` がキャンセルされます．
- 上記の実行モデルの変更（ブロッキング処理の禁止）は，従来形式のスクリプトにも当てはまります．

新しく書くスクリプトや，大きく修正するスクリプトは，`Tasklet` を使う形式に移行することをお勧めします．

```python
# 以前（従来形式）
from slowpy.control import control_system as ctrl
V = ctrl.ethernet(host, port).scpi().command('MEAS:VOLT:DC')

def _loop():
    ctrl.stream('voltage', V)
    ctrl.sleep(1)

# 現在（Tasklet 形式）
from slowpy.control import control_system as ctrl
from slowpy.mesh import Tasklet
tasklet = Tasklet()
V = ctrl.ethernet(host, port).scpi().command('MEAS:VOLT:DC')

@tasklet.loop(interval=1)
async def read_voltage():
    await ctrl.aio_stream('voltage', await V.aio_get())
```

#### タスクの設定
- `slowdash.yaml` の task 設定の `auto_load` は `auto_start` になりました（`auto_load` も引き続き使えます）．
- タスク設定の `namespace` / `prefix` はなくなりました．関数の呼び出しには，常にタスク名（`name`）を使います．


#### ユーザーモジュールとの違い
ユーザーモジュール（User Module）の仕組みは変わっていません．
ユーザーモジュールはサーバーのプロセスに読み込まれるプラグインで，SlowDash の `app` にアクセスしたり，Slowlette で Web API を追加したりできます．
独立したプロセスとして動作する SlowTask とは，目的が明確に異なります．


## 3. HTML フォームパネル

#### ボタン名の修飾子の廃止
ボタン名に付けていた `await`，`reentrant` などの修飾子（例: `name="reentrant test.set_V0()"`）は廃止されました．
現在は，修飾子は警告を出して無視されます．
同じ動作は，スクリプト側の `concurrency` オプションで指定します．

| 以前のボタン名の修飾子 | 現在のスクリプト側の指定 |
|---|---|
| （なし） | `@tasklet.mesh.export(concurrency='single')` |
| `await` | `@tasklet.mesh.export()`（デフォルトの `concurrency='sync'`） |
| `reentrant` | `@tasklet.mesh.export(concurrency='parallel')` |

従来形式のスクリプトでは `concurrency` を指定できないので，すべて `sync` として扱われます．

#### `sd-live` の廃止とフォームの同期
`<input>` の `sd-live` 属性は廃止されました．
代わりに，`<form>` に `name` 属性を付けると，その中の名前付きの入力要素の値が，変更のたびにサーバーに送られ，
- 同じフォームを表示しているすべてのブラウザで同期され，
- サーバーの再起動後も復元されます．

```html
<form name="hv_control">
  V0: <input type="number" name="V0"> <button name="test.set_V0()">Set</button>
</form>
```

フォームの値は，SlowTask から `ctrl.form('hv_control')` で読み書きできます．
フォームの値の保存先として，プロジェクトディレクトリに `sd_management` ディレクトリが作られます．
バージョン管理の対象から外す場合は `.gitignore` などに追加してください．


## 4. プロジェクトの構成
| 以前 | 現在 |
|---|---|
| プロジェクトファイル `SlowdashProject.yaml` | `slowdash.yaml` |
| コンテンツディレクトリ `config` | `sd_contents` |

以前の名前も引き続き使えます（起動時に非推奨の警告が出ます）．
`config` は，`sd_contents` が存在しない場合にだけ使われます．


## 5. リバースプロキシ
ブラウザへのデータのストリーミングが，ロングポーリングから SSE（Server-Sent Events）に変わりました．
リバースプロキシを使っている場合は，`ExampleProjects/ReverseProxy` の設定例を参考に設定を見直してください．

- ロングポーリングのための長いタイムアウト（`proxy_read_timeout 8640000s` など）は不要になりました．
- WebSocket の Upgrade 設定は，SlowMQ をプロキシ経由で公開する場合だけ必要です．

#### ブラウザの同時接続数の制限
SSE では，SlowDash を表示しているブラウザのタブごとに，サーバーへの接続が常に一つ開いたままになります．
HTTP/1.1 では，ブラウザは同じサーバーへの同時接続数を 6 程度に制限しているため，同じ SlowDash のページを複数のタブで開くと，この制限にかかって接続できなくなり，"No Server Response" などと表示されることがあります．

これは，リバースプロキシなどを介して，ブラウザとの接続を HTTP/2 にすることで回避できます．
HTTP/2 では，一つの接続の上で複数のリクエストを同時に扱えるため，この制限はかかりません．
`ExampleProjects/ReverseProxy` の設定例（Nginx，Apache）では HTTP/2 が有効になっています．
なお，ブラウザは HTTPS でしか HTTP/2 を使わないので，プロキシで HTTPS を設定する必要があります．


## 6. Web API
Web API を直接使っている場合（外部のクライアントや，API を上書きするユーザーモジュールなど）は，コンテンツ関係の URL が変わっています．
以前の URL は使えません（404 になります）．

| 以前 | 現在 |
|---|---|
| `/api/config/contentlist` | `/api/content/itemlist` |
| `/api/config/content/FILENAME` | `/api/content/item/FILENAME` |
| `/api/config/filelist` | `/api/content/filelist` |
| `/api/config/file/FILENAME` | `/api/content/file/FILENAME` |

アイテムの一覧の各エントリのキー `config_file`，`config_error`，`config_error_line` は，それぞれ `content_file`，`content_error`，`content_error_line` になりました．
`/api/config` はプロジェクトの公開情報（バージョン，プロジェクト名など）を返すもので，これまで通り使えます．


# 新機能

#### SlowMesh と SlowTask
- PubSub，RPC，Registry による，タスク間・タスクとブラウザ間の通信
- タスクの開始・停止・強制終了（kill）・登録解除（purge）をタスクパネルから操作
- `slowdash-task` コマンドによる，サーバーと独立したタスクの起動（サーバーの再起動後に自動で再接続）
- `Tasklet` のデコレータ（`@tasklet.initialize()`，`@tasklet.loop()`，`@tasklet.schedule()`，`@tasklet.content()` など）によるタスクの記述
- `@tasklet.content()` による，`sd_contents` のファイル（HTML フォームやレイアウトなど）の動的生成
- 外部から呼ばれる関数の同時実行オプション（`concurrency='sync'|'single'|'parallel'`）

#### リモートタスク
`slowdash.yaml` の task 設定に `host` を指定すると，ssh を使ってタスクをリモートホスト上で実行できます．
サーバーが Linux（または WSL）であること，パスワードなしで ssh ログインできることなど，いくつかの条件が必要です．
詳しくは Scripting の「リモートタスク」の節を参照してください．

#### ログとコンソール
- Python のログ（`logging`）がタスクから SlowMesh に送られ，ログパネルに表示される
- タスクの標準入出力（コンソール）をタスクパネルで見られる
- システムの状態を表示する SlowInspect（メッセージやデータのスループットなど）

#### SlowPy
- PID 制御ノード
- `ramping()` がスレッドまたは async タスクとして動作するようになった
- Matplotlib の `pyplot.show()`，`Figure.show()`，`Figure.savefig()` で図をストリーミングできるようになった（スクリプトに SlowDash 固有のコードが不要）
- SQL データストアが NumPy の値を受け付けるようになった

#### Toolbox
汎用の SlowTask スクリプトを共有部品として使える Toolbox が追加されました．
task 設定でタスク名の前に `@toolbox/` を付けて使います（例: `data_request_redis`）．

#### Web UI
- ツリー表示の折りたたみ
- Histogram2d の描画の改善
- サーバーの再起動を検出して自動で再接続・ページを再読み込み

#### 文書
- [Scripting](https://slowproj.github.io/slowdash/Scripting_JP.html)（Controls Script を置き換え，SlowMesh の使い方を含む）
- [SlowMesh](https://slowproj.github.io/slowdash/Mesh_JP.html)


# 既知の制約
- リモートタスクは，サーバーが macOS の場合は SlowDash の異常終了時のクリーンアップが完全ではなく，ネイティブの Windows では使えません．
- HTTP/1.1 で直接接続している場合，同じサーバーの SlowDash のページを多数（6 程度以上）のタブで開くと，ブラウザの同時接続数の制限により接続できなくなります．HTTP/2 のリバースプロキシを使うと回避できます（「5. リバースプロキシ」を参照）．
