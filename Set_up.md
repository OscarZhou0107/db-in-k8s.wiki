# set up process
on each terminals
- cargo run -- --sequencer
- cargo run 0 --dbproxy
- cargo run 1 --dbproxy
- cargo run -- --scheduler
 
db_index is limited by the dbproxy instance defined in conf.toml
```
[scheduler]
addr = "127.0.0.1:2077"
admin_addr = "127.0.0.1:9999"
#disable_early_release = true
#disable_single_read_optimization = true

[sequencer]
addr = "127.0.0.1:19876"

[[dbproxy]]
addr = "127.0.0.1:38875"
#sql_conf = "host=34.70.104.125 port=5432 dbname=tpcw user=postgres password=Abc@123"
[dbproxy.db_mock_latency]
begintx = {mean = 30, stddev = 10}
endtx = {mean = 20, stddev = 10}
read = {mean = 20, stddev = 10}
write = {mean = 30, stddev = 10}

[[dbproxy]]
addr = "127.0.0.1:38876"
#sql_conf = "host=34.69.18.204 port=5432 dbname=tpcw user=postgres password=Abc@123"
[dbproxy.db_mock_latency]
begintx = {mean = 30, stddev = 10}
endtx = {mean = 20, stddev = 10}
read = {mean = 20, stddev = 10}
write = {mean = 30, stddev = 10}

```

db proxy is using mockdb, it can be changed later to real posgres if needed, but currently we will keep run the mockdb version for simplicity 