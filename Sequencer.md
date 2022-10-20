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
### handler.rs
```
use super::core::State;
use crate::comm::scheduler_sequencer::*; ???
use crate::util::conf::SequencerConf; // use SequencerConf
use crate::util::tcp; //there is a tcp, need to look up
use futures::prelude::*; ???
use std::sync::Arc;
use tokio::net::TcpStream; //check https://actix.rs/actix-web/actix_web/rt/index.html
use tokio::sync::{oneshot, Mutex};
use tokio_serde::formats::SymmetricalJson;
use tokio_serde::SymmetricallyFramed;
use tokio_util::codec::{FramedRead, FramedWrite, LengthDelimitedCodec};
use tracing::{field, info, info_span, instrument, trace, warn, Instrument, Span};
```