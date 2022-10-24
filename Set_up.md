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

# Client input
use client.py under /load_generator/client.py
- change the max_time to a lower time span, current is 6000s which is 100min
- following argument accordingly or use following command with changing the path to your own's
`python client.py --port 2077 --c_id 0 --ip 127.0.0.1 --path /Users/Oscar/dv-in-rust-main/load_generator`

```
    parser = argparse.ArgumentParser()
    parser.add_argument("--port", type=int, default=1077)
    parser.add_argument("--c_id", type=int)
    parser.add_argument("--mix", type=int, default=0)
    parser.add_argument("--debug", type=int, default=0)
    parser.add_argument("--mock_db", type=int, default=0)
    parser.add_argument("--ip", type=str, default='128.100.13.240')
    parser.add_argument("--path", type=str, default='/groups/qlhgrp/dv-in-rust/load_generator/')
```

it will generate output under /perf, unzip the files and check the perf stat

# Oct 24, 2022 - K8s: Instructions on running TPC-W
## Load Generator Side
Until now, we have deployed the load_generator onto a docker container. The following instructions mean to run TPC-W benchmarking from the load_generator container to the rest of the systems on localhost:
```
# on each terminal, set up the servers on the localhost
- cargo run -- --sequencer
- cargo run 0 --dbproxy
- cargo run 1 --dbproxy
- cargo run -- --scheduler

# Setup the load generator
cd load_generator
# This will build the docker image from the Dockerfile in the directory
docker build -t load_generator ./
# Run the image. Note that "--add-host=host.docker.internal:host-gateway" means to 
# direct the existence of "host.docker.internal" to the local host
docker run --add-host=host.docker.internal:host-gateway load_generator
```

## Server side
Successfully set up the environment on the ubuntu_1804 container and compiled the project.
Should be ready to start the TPCW testing shortly
