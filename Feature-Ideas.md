### Application Packages
#### Goal
- Provide a read-to-use package including project setting, control scripts and plots

### SCPI SlowDash
#### Goal
- Provide a convenient interface for external software to control SlowDash using SCPI
- Also usable for distributed SlowDash systems, with keeping each component independent
#### Implementation
- SlowPy SlowDash-HTTP + Scpization + Node Exports
- Implement as a user module, put it in `plugins`, optional loading from there

### File-based Blob Store
#### Goal
- Enable blob data store for all types of databases
- Even for database systems with blob capability, separating big chunk data might be convenient
- Also access to the data (photo etc) is easier
#### Implementation
- In database tables, store file path instead of storing blob

### Measurement Archive

### Period Table

### Web SVG Editor

### Flexible Layout
