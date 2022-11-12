# implementation plan
### static scale, before any user input
1. send args needed for dbproxy conf to set up a new db to admin 
2. admin will execute commands on terminals use shell programming
3. adjust code in scheduler to connect to the new db proxy


1. edit dbproxy transceiver to have new message type, let old db know the addr of the new db
2. edit scheduler transceiver 
```
pub enum TransceiverRequest {
    DbproxyMsg {
        dbproxy_addr: SocketAddr,
        dbproxy_msg: Message,
    },
    DbproxyLoad,
    newDbAddr,
}
```