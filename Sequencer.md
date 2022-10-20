### Sequencer
- `sequenecer_main()` - main entrance
- Handler
  - For every incomming tcp connection - `tokio::spawn()`
  - For each incomming tcp connection
    - Run until the connection is closed
    - Process all requests through this connection
    - Receive a single request, process the request, and send one response back
  - Keep a central state for versions assigned for each table
  - Lifetime is till all incoming connections are closed if the max connection is set
### mod.rs
```
mod core;
mod handler;
pub use handler::main;
```