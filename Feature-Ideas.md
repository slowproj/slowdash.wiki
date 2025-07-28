## SlowPy Control Configuration by YAML
A YAML file below
```YAML
slowpy_control:
  node:
    type: ethernet
    args: { "host": "192.168.1.29", "port": 17674 }
    node:
      type: scpi
      node:
        - type: command
          name: V
          args: "MEASURE:V"
          get_in_loop: true
        - type: command
          name: A
          args: "MEASURE:A"
          get_in_loop: true
        - type: command
          name: OUTPUT
          args: "OUTPUT"
          set_on_init: "ON"
          get_in_loop: true
```
corresponds to
```python
from slowpy.control import control_system as ctrl
scpi = ctrl.ethernet(host="192.168.1.29", port=17674).scpi()
V = scpi.command("MEASURE:V")
A = scpi.command("MEASURE:A")
OUTPUT = scpi.command("OUTPUT")

ctrl.export(V, "V")
ctrl.export(A, "A")
ctrl.export(OUTPUT, "OUTPUT")

async def _initialize():
  OUTPUT.set("ON")

async def _loop():
  await ctrl.publish(V)
  await ctrl.publish(A)
  await ctrl.publish(OUTPUT)
  await ctrl.aio_sleep(INTERVAL)
```

- A slowtask script, named `task-slowpy_control.py` will be placed under `slowdash/app/plugin`.
- The YAML file name is a parameter to the task.
- One YAML per task, only one `task-slowpy_control` can be imported -> SlowDash multi-process
  - Or change the (internal) module name on loading in `sd_usermodule.py`.

## Python variable intercepting 
#### Goal
For a very standard python script, not importing any SlowPy library etc.,
```python
import time, random
x = 0
while True:
  x += 2 * random.random() - 1
  time.sleep(1)
```
Call `ControlSystem.export()` for any global variables from SlowDash side: 
```yaml
slowdash_project:
  task:
    name: random_walk
    export: [ "x" ]
```
#### Implementation
- After the task module is loaded, obtain the variable from the module object and `export()` it.
- Maybe a regex/glob pattern for variable names would be useful.

## Measurement Archive and Catalog
#### Goal
- Archive measurement data and plots together
- Index table with filter/search capability

## Period Table
#### Goal
- Select a time range using a run number, measurement campaign, etc.
- Possible integration with (user) run tables
#### Implementation
- User query/list to get the time ranges?

## Application Packages
#### Goal
- Ready-to-use packages, including project settings, control scripts, and plots
#### Problems
- How to apply application-specific configurations
- How to compile C++ programs
- How to bundle vendor libraries

## File-based Blob Store
#### Goal
- Enable blob data store for all types of databases
- Even for database systems with blob capability, separating big-chunk data might be convenient
- Also access to the data (photos etc) is easier
#### Implementation
- In database tables, store file path instead of storing blob
- Store files in directories organized by channels and then timestamps

## SCPI SlowDash
#### Goal
- Provide a convenient interface for external software to control SlowDash using SCPI
- Also usable for distributed SlowDash systems, with keeping each component independent
#### Implementation
- SlowPy SlowDash-HTTP + Scpization + Node Exports
- Implement as a user module, put it in `plugins`, optional loading from there

## Flexible Layout
#### Goal
- Enable arbitrary layout of panels
#### Problems
- How to describe the layout
- Make it consistent with the current grid structure
#### Hints
- Matplotlib subplots
- CSS Grid
- Nested grids / "Container" panel

