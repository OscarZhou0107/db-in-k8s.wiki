# Overview
- `dbproxy_main()` - main entrance
- Modularized, decoupled, running concurrently, communicate through channels
  - Transceiver, receive and reply client Scheduler
  - Dispatcher, process sql requests
- Dispatcher
  - FIFO `Queue` in order of request receiving order from Scheduler from `Transceiver::Receiver`
  - Manages a DbVN
  - An event loop that is triggered by new incoming requests into the `Queue` or a version release
  - For each iteration:
    - Find requests that have their version ready, and can be executed
    - If multiple requests of the same transaction are in the Queue, only the first one is checked
  - Each transaction is spawned as a separate task, with a channel open for receiving subsequent requests
    within the same transaction
  - Once the request is finished, the reply will be sent to `Transceiver::Responder`
  - Once the transaction is finished, the task is shutdown
- Transceiver
  - Manges a single `TcpStream` socket. The socket is used for reading and writing to Scheduler concurrently.
  - Two separate event loops in parallel:
    - Receiver: receiving request from Scheduler and push into the `Queue`
    - Responder: send response back to Scheduler, also performs version release

###  Main.rs
calls to following sub_main function
```
// Map that holds all ongoing transactions
let transactions = Arc::new(Mutex::new(HashMap::new()));

// Global version
let version = Arc::new(Mutex::new(DbVersion::new(Default::default())));

// PendingQueue
let pending_queue = Arc::new(Mutex::new(PendingQueue::new()));

// Responder sender and receiver
let (responder_sender, responder_receiver) = mpsc::channel(100);
```
core struct
```
pub struct DbVersion {
    pub db_version: DbVN,
    notify: Arc<Notify>,
}
pub struct DbVN(HashMap<String, VN>);
```
### Pending Queue
queries that are not yet version ready are pushed to a queue. Queries
from all transactions are stored in this queue and there could be multiple queries from the
same transaction lined up in the queue at the same time. All the queries in the queue are in the
order of arrival at the database proxy. Therefore an early query is always in front of the later
queries within the same transaction
```
pub struct PendingQueue {
    pub queue: Vec<QueueMessage>,
    pub highest_contained_version: HashMap<String, u64>, 
    pub notify: Arc<Notify>,
}
pub struct QueueMessage {
    pub identifier: RequestMeta,
    pub operation_type: Task,
    pub msql: Msql,
    pub versions: TxVN,
}
pub struct RequestMeta {
    pub client_addr: SocketAddr,
    pub cur_txid: usize, //+1 if txn finish
    pub request_id: usize,
}

pub enum Task {
    READ,
    SINGLEREAD,
    WRITE,
    ABORT,
    COMMIT,
}
pub enum Msql {
    BeginTx(MsqlBeginTx),
    Query(MsqlQuery),
    EndTx(MsqlEndTx),
}
pub struct TxVN {
    tx: Option<String>,
    /// A single vec storing all W and R `TxTableVN` for now
    txtablevns: Vec<TxTableVN>,
    uuid: Uuid,
}
pub struct MsqlQuery {
    query: String,
    tableops: TableOps,
    ertables: EarlyReleaseTables,
}
pub enum AccessPattern {
    WriteOnly,
    ReadOnly,
    Mixed,
}
```
Pending queue contains the QueueMessage vector and a hashmap contained the highest version number for each table, this number will check if any query in the pending queue can proceed.

### Receiver
The receiver is a separate functional module that runs on an async thread, known as the actor
design pattern, which is actively listening to the receiving channel of the socket established
with the scheduler. All the incoming requests from the scheduler firstly reach the receiver
module. Once the receiver receives a SQL query from the scheduler, it produces a task and
pushes it to the FIFO task queue directly, and notify the dispatcher about the new task.

receiver have two halfs: receiver and responder
```
let (tcp_read, tcp_write) = tcp_stream.into_split();
let receiver = Receiver::new(pending_queue.clone(), tcp_read);
let responder = Responder::new(responder_receiver, version, tcp_write);

pub struct Receiver {
    pending_queue: Arc<Mutex<PendingQueue>>,
    tcp_read: OwnedReadHalf,
}

pub struct Responder {
    receiver: mpsc::Receiver<QueryResult>,
    version: Arc<Mutex<DbVersion>>,
    tcp_write: OwnedWriteHalf,
}
```
receiver will receive Sql request and call `pending_queue.lock().await.emplace(meta, request, versions);`
