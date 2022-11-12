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
  - oneshot channel for stop
  - mutex lock on shared data structure, based on testing, the lock is not in contention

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

Three flavors
```
/// Main entrance for Sequencer
///
/// Three flavors:
/// 1. Unlimited, the server will keep running forever.
/// 2. Limit the total maximum number of input connections,
/// once reaching that limit, no new connections are accepted.
/// 3. Admin port, can send `kill`, `exit` or `quit` in raw bytes
/// to the admin port, which will then force to not accept any new
/// connections.
```
/o2versioner/src/comm/scheduler_sequencer.rs
```
//! Communication between scheduler and sequencer

use crate::core::{ClientMeta, MsqlBeginTx, TxVN};
use serde::{Deserialize, Serialize};

#[derive(Debug, strum::AsRefStr, Serialize, Deserialize)]
pub enum Message {
    Invalid,
    RequestTxVN(ClientMeta, MsqlBeginTx),
    ReplyTxVN(Option<TxVN>),
    RequestBlock,
    RequestUnblock,
    ReplyBlockUnblock(String),
    RequestStop,
    ReplyStop,
}
```

It use the shared state:
`pub struct State {
    vn_record: HashMap<String, TableVNRecord>,
    is_vn_record_blocked: bool,
}` 

Sequencer will spawn the `start_tcplistener()` as future, `start_tcplistener()` is a helper function to bind to a `TcpListener` and forward all incomming `TcpStream` to `connection_handler`.

```
/// Note:
/// 1. `addr` is the tcp port to bind to
/// 2. `connection_handler` is a `FnMut` closure takes in `TcpStream` and returns `Future<Output=()>`
/// 3. `max_connection` can be specified to limit the max number of connections allowed. Server will shutdown immediately once `max_connection` connections are all dropped.
```
`connection_handler` includes following codes
```
let stop_tx_cloned = stop_tx.clone();
let state_cloned = state.clone();
process_connection(tcp_stream, state_cloned, stop_tx_cloned)
```
`process_connection(tcp_stream, state_cloned, stop_tx_cloned)` will process the `tcp_stream` for a single connection, Will process all messages sent via this `tcp_stream` on this tcp connection. Once this tcp connection is closed, this function will return

Question: what is doing there?
```
// Delimit frames from bytes using a length header
let delimited_read = FramedRead::new(tcp_read, LengthDelimitedCodec::new());
let delimited_write = FramedWrite::new(tcp_write, LengthDelimitedCodec::new());

// Deserialize/Serialize frames using JSON codec
let serded_read = SymmetricallyFramed::new(delimited_read, SymmetricalJson::<Message>::default());
let serded_write = SymmetricallyFramed::new(delimited_write, SymmetricalJson::<Message>::default());
```

It then matching msg with message type and process req, example:
```
 Message::RequestTxVN(client_meta, sqlbegintx) => {
                        Span::current().record("client", &&client_meta.to_string()[..]);
                        info!("<- {:?}", sqlbegintx);
                        let txvn = state_cloned.lock().await.assign_vn(sqlbegintx);
                        trace!("-> {:?}", txvn);
                        Ok(Message::ReplyTxVN(txvn))
                    }
```

core.rs
core data struct
```
/// Version number info for a single table
struct TableVNRecord {
    next_for_read: VN,
    next_for_write: VN,
}
```
```
/// Version numbers of tables declared by a transaction
pub struct TxVN {
    tx: Option<String>,
    /// A single vec storing all W and R `TxTableVN` for now
    txtablevns: Vec<TxTableVN>,
    uuid: Uuid,
}
```
```
/// Version number of a table of the transaction
pub struct TxTableVN {
    pub table: String,
    pub vn: VN,
    pub op: RWOperation,
}
```
assign_vn code flow:
- return `TxVN` for the whole transaction
- `TxVN` includes multiple `TxTableVN` for each table op
- `TxTableVN` get VN from hashtable from shared `State`, key is `tableop.table().to_string()`
-  then got TableVNRecord for this table and call `assign` to assign the `next_to_read` or `next_to_write`
