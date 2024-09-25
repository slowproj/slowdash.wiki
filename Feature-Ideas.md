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

## Web SVG Editor
#### Goal
- Provide a convenient way to create and edit the dashboard base image
#### Implementation
- Use Method-Draw?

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

