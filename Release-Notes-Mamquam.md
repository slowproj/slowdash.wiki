# SlowDash "Mamquam" Release Notes

This document summarizes the changes from the previous release, "Stawamus" (2605), to "Mamquam", and the steps to migrate existing projects.

For details of each feature, see the documentation of the current version:

- [Scripting](https://slowproj.github.io/slowdash/Scripting.html): how to write SlowTask scripts (replaces the former Controls Script)
- [SlowMesh](https://slowproj.github.io/slowdash/Mesh.html): the SlowMesh and SlowTask mechanisms
- [Panels](https://slowproj.github.io/slowdash/Panels.html#html-form): HTML form panels

To be able to use the old version, the latest Stawamus before merging Mamquam is tagged as `261129`, and the `stawamus` branch is created from that point.

# Overview

The biggest change is the execution model of SlowTasks.

- **SlowTasks are now executed as independent processes, instead of threads in the server**
  - complete cleanup on exit
  - each task can be started and stopped independently
  - tasks can be started independently of the server, or run on remote hosts
- **SlowMesh is introduced for communication between tasks**
  - PubSub, RPC, and Registry (key-value store)
  - logs, consoles (standard I/O), and heartbeats are also sent over SlowMesh
- **Web form values are now synchronized and preserved**
  - input values are immediately synchronized across all browsers displaying the same form
  - form values are restored after a server restart

Because of these changes, **existing SlowTask scripts and HTML forms might need modifications**.
Go through the "Migration Steps" below from the top.

Also, as data streaming to browsers now uses SSE, opening the same SlowDash page in multiple tabs might hit the browser's limit on simultaneous connections, showing messages such as "No Server Response".
This can be avoided by connecting browsers over HTTP/2, through a reverse proxy for example (see "5. Reverse Proxy").


# Migration Steps

## 1. Requirements and Installation

#### Python 3.11 or later is now required
Previously, 3.10 or later was required.
SlowDash consistently requires a Python version that has not reached its end of life (EOL), and this change follows the EOL of Python 3.10 (October 2026).
The default Python of Ubuntu 22.04 is 3.10, and that of RHEL 9 and its derivatives is 3.9; on these systems, a newer Python must be installed.

#### Updating
There are several changes from Stawamus to Mamquam that break backward compatibility.
For the update, it is safer to rename and keep the existing SlowDash, and then make a new installation.
If problems occur, you can switch the SlowDash version to use just by running `source PATH/TO/SLOWDASH_TO_USE/bin/slowdash-bashrc`.
In the renamed existing SlowDash, run `make` again to update the installation paths (otherwise, the settings of the old version keep pointing to the new installation).
```console
$ cd PATH/TO/SLOWDASH/..
$ mv slowdash slowdash_Stawamus
$ (cd slowdash_Stawamus && make && cd ..)    # keep the old version executable
$ git clone https://github.com/slowproj/slowdash
$ cd slowdash
$ make
$ source bin/slowdash-bashrc
```

To update the existing SlowDash instead, run `make update` as in the usual update procedure:
```console
$ cd PATH/TO/SLOWDASH
$ make update
```
If you run `git pull` manually, always add `--recurse-submodules` (`git pull --recurse-submodules`, then `make`).
Forgetting this mixes sources of different versions, which makes it very difficult to find the cause of problems.

`make` checks the Python version and stops with an error if it is older than 3.11.
If the system Python is too old, install a newer one using pyenv etc. (see the [Related Tools section](https://slowproj.github.io/slowdash/RelatedTools_JP.html) of the documentation).
If a venv created with an older Python causes problems, delete the `venv` directory and run `make` again.

The `slowdash` command is now a command in `PATH`, not an alias.
The `source PATH/TO/SLOWDASH/bin/slowdash-bashrc` line in your `.bashrc` works as it is (the old alias is removed automatically).
A new command, `slowdash-task`, has also been added.

#### Starting the `slowdash` command
Running `slowdash` without arguments now starts the web server at port 18881.
Previously, `slowdash` ran in the command-line mode if `--port` was not given; now the command-line mode is used only when an API command is given, as in `slowdash COMMAND`.

#### Docker
The Docker image is now based on Python 3.13.
SlowTasks can be started inside the container.


## 2. SlowTask Scripts

#### Change of the execution model
Previously, SlowTasks were executed in threads in the server process.
Now each task runs as an independent process, with **single-threaded asynchronous (async) processing**.
Therefore, if a script blocks, everything in the task (calls from outside, heartbeats, etc.) stops.

- Use `await ctrl.aio_sleep()` or `await asyncio.sleep()` instead of `time.sleep()` or `ctrl.sleep()`
- Use `await device.aio_wait(timeout=...)` instead of `device.wait()`
  - Move blocking operations without an async version to another thread with `await asyncio.to_thread(func, ...)`
- Use `@tasklet.loop(interval)` instead of writing your own `while` loop

#### Removal of implicit `get()` / `set()` on ControlNode
All implicit `get()` / `set()` calls through operators and type conversions on ControlNode have been removed.
Always call `get()` / `set()` (or `aio_get()` / `aio_set()`) explicitly.

```python
# Before
Vout <= 10
Vout(10)
v = float(V)
print(V)
if V == 1: ...

# Now
Vout.set(10)
v = V.get()
print(V.get())
if V.get() == 1: ...
```

**Caution**: comparison (`==`, `!=`) and truth-value testing (`if node:`) now also apply to the node object, not to its value. Unmodified code does not raise an error; the conditions silently change.
`if node == 1:` is always False, and `if node:` is always True.

#### `ctrl.export()` replaced with `ctrl.expose()`
`ctrl.export(obj, name)`, which exposes variables etc. to browsers, has been removed.
Use `ctrl.expose(name, obj)` instead (note the reversed argument order).
`ctrl.expose()` must be called inside or after the `@tasklet.initialize()` function, or `ctrl.bind_tasklet(tasklet)` must be called beforehand.

```python
# Before
ctrl.export(V0, 'V0')

# Now
@tasklet.initialize()
async def initialize():
    ctrl.expose('V0', V0)
```

Dataclasses, dicts, and SlowPy data elements (histograms etc.) can now also be exposed.

#### Execution time of functions called from outside
By default, a function called from outside (such as from a browser) is executed when it is called, and the caller waits for it to finish (the timeout is 5 seconds by default).
Previously, functions were executed in a separate thread, so time-consuming processing could be written directly in a function; now the entire task stops while a function is running.
**Make functions return immediately (as a guideline, within 1 second).**

For time-consuming processing, use one of the following.
For details, see the "Execution Time of Exported Functions" section of Scripting.

- Make a state machine: the function only changes the state, and the processing is done in `@tasklet.loop()`
- Run the function in the background by specifying, for example, `@tasklet.mesh.export(concurrency='single')`
- Use SlowPy nodes that have threads or async tasks, such as ramping and PID

#### Old-style scripts without Tasklet
Old-style scripts that do not use `Tasklet` still work in a compatibility mode.
`_initialize(params)`, `_finalize()`, `_run()`, `_loop()`, `_get_html()`, and `_get_layout()` are recognized, and functions whose names do not start with `_` are exposed as functions callable from outside.
However, the following points differ from before:

- Make `_loop()` an async function. If it is a normal function, a warning is shown and a 0.1 second wait is inserted between calls.
- Make `_run()` an async function. If it is a normal function, other functions will not be called.
- `_halt()` is not called. When the task is stopped, the running `_run()` and `_loop()` are cancelled.
- The change of the execution model described above (no blocking operations) applies to old-style scripts as well.

For new scripts, or scripts to be largely modified, migrating to the `Tasklet` style is recommended.

```python
# Before (old style)
from slowpy.control import control_system as ctrl
V = ctrl.ethernet(host, port).scpi().command('MEAS:VOLT:DC')

def _loop():
    ctrl.stream('voltage', V)
    ctrl.sleep(1)

# Now (Tasklet style)
from slowpy.control import control_system as ctrl
from slowpy.mesh import Tasklet
tasklet = Tasklet()
V = ctrl.ethernet(host, port).scpi().command('MEAS:VOLT:DC')

@tasklet.loop(interval=1)
async def read_voltage():
    await ctrl.aio_stream('voltage', await V.aio_get())
```

#### Task configuration
- `auto_load` in the task configuration of `slowdash.yaml` is now `auto_start` (`auto_load` can still be used).
- `namespace` / `prefix` in the task configuration has been removed. Functions are always called with the task name (`name`).


#### Difference from user modules
The user module mechanism has not changed.
A user module is a plugin loaded into the server process; it can access the SlowDash `app` and add Web APIs with Slowlette.
Its purpose is clearly different from that of SlowTasks, which run as independent processes.


## 3. HTML Form Panels

#### Removal of button-name qualifiers
The qualifiers on button names, such as `await` and `reentrant` (e.g., `name="reentrant test.set_V0()"`), have been removed.
Now the qualifiers are ignored with a warning.
The same behaviors are specified with the `concurrency` option on the script side.

| Former button-name qualifier | Current specification on the script side |
|---|---|
| (none) | `@tasklet.mesh.export(concurrency='single')` |
| `await` | `@tasklet.mesh.export()` (default `concurrency='sync'`) |
| `reentrant` | `@tasklet.mesh.export(concurrency='parallel')` |

As `concurrency` cannot be specified in old-style scripts, all functions are treated as `sync` there.

#### Removal of `sd-live` and form synchronization
The `sd-live` attribute of `<input>` has been removed.
Instead, if a `<form>` has a `name` attribute, the values of the named input elements in it are sent to the server on every change, and they are
- synchronized across all browsers displaying the same form, and
- restored after a server restart.

```html
<form name="hv_control">
  V0: <input type="number" name="V0"> <button name="test.set_V0()">Set</button>
</form>
```

The form values can be read and written from a SlowTask with `ctrl.form('hv_control')`.
An `sd_management` directory is created in the project directory to store the form values.
To exclude it from version control, add it to `.gitignore` etc.


## 4. Project Structure
| Before | Now |
|---|---|
| Project file `SlowdashProject.yaml` | `slowdash.yaml` |
| Contents directory `config` | `sd_contents` |

The old names can still be used (a deprecation warning is shown at startup).
`config` is used only if `sd_contents` does not exist.


## 5. Reverse Proxy
Data streaming to browsers has changed from long polling to SSE (Server-Sent Events).
If you use a reverse proxy, review its configuration, referring to the examples in `ExampleProjects/ReverseProxy`.

- The long timeouts for long polling (such as `proxy_read_timeout 8640000s`) are no longer necessary.
- The WebSocket Upgrade settings are necessary only if SlowMQ is exposed through the proxy.

#### Browser limit on simultaneous connections
With SSE, each browser tab displaying SlowDash keeps one connection to the server open all the time.
Over HTTP/1.1, browsers limit the number of simultaneous connections to the same server to about six, so opening the same SlowDash page in multiple tabs can hit this limit, and the page fails to connect, showing messages such as "No Server Response".

This can be avoided by connecting browsers over HTTP/2, through a reverse proxy for example.
HTTP/2 handles multiple requests simultaneously over a single connection, so this limit does not apply.
The examples in `ExampleProjects/ReverseProxy` (Nginx and Apache) have HTTP/2 enabled.
Note that browsers use HTTP/2 only over HTTPS, so HTTPS must be configured on the proxy.


## 6. Web API
If you use the Web API directly (external clients, user modules overriding APIs, etc.), note that the URLs related to contents have changed.
The old URLs no longer work (they return 404).

| Before | Now |
|---|---|
| `/api/config/contentlist` | `/api/content/itemlist` |
| `/api/config/content/FILENAME` | `/api/content/item/FILENAME` |
| `/api/config/filelist` | `/api/content/filelist` |
| `/api/config/file/FILENAME` | `/api/content/file/FILENAME` |

The keys `config_file`, `config_error`, and `config_error_line` of each entry in the item list are now `content_file`, `content_error`, and `content_error_line`, respectively.
`/api/config`, which returns the public project information (version, project name, etc.), works as before.


# New Features

#### SlowMesh and SlowTask
- Communication among tasks, and between tasks and browsers, with PubSub, RPC, and Registry
- Start, stop, kill, and purge (unregister) of tasks from the task panel
- Starting tasks independently of the server with the `slowdash-task` command (automatically reconnected after a server restart)
- Writing tasks with `Tasklet` decorators (`@tasklet.initialize()`, `@tasklet.loop()`, `@tasklet.schedule()`, `@tasklet.content()`, etc.)
- Dynamic generation of files in `sd_contents` (HTML forms, layouts, etc.) with `@tasklet.content()`
- Concurrency option for functions called from outside (`concurrency='sync'|'single'|'parallel'`)

#### Remote tasks
By specifying `host` in the task configuration of `slowdash.yaml`, a task can be run on a remote host using ssh.
Several conditions are required, such as the server running on Linux (or WSL) and passwordless ssh login.
For details, see the "Remote Tasks" section of Scripting.

#### Logs and consoles
- Python logs (`logging`) are sent from tasks over SlowMesh and displayed in the log panel
- Standard I/O of tasks (console) can be viewed in the task panel
- SlowInspect, displaying the system status (message and data throughputs, etc.)

#### SlowPy
- PID control node
- `ramping()` now runs as a thread or an async task
- Matplotlib figures can be streamed with `pyplot.show()`, `Figure.show()`, and `Figure.savefig()` (no SlowDash-specific code needed in scripts)
- SQL data stores now accept NumPy values

#### Toolbox
Toolbox has been added, with which general-purpose SlowTask scripts can be used as shared components.
Use it by prefixing the task name with `@toolbox/` in the task configuration (e.g., `data_request_redis`).

#### Web UI
- Collapsible tree view
- Improved Histogram2d rendering
- Detection of server restarts, with automatic reconnection and page reloading

#### Documentation
- [Scripting](https://slowproj.github.io/slowdash/Scripting.html) (replaces Controls Script, including how to use SlowMesh)
- [SlowMesh](https://slowproj.github.io/slowdash/Mesh.html)


# Known Limitations
- For remote tasks, cleanup on an abnormal termination of SlowDash is not complete if the server runs on macOS, and remote tasks cannot be used on native Windows.
- When connecting directly over HTTP/1.1, opening SlowDash pages of the same server in many (about six or more) tabs fails to connect, due to the browser's limit on simultaneous connections. This can be avoided by using a reverse proxy with HTTP/2 (see "5. Reverse Proxy").
