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