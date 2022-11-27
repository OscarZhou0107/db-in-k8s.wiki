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
```
python client.py --port 2077 --mix 2 --debug 1 --c_id 0 --ip 127.0.0.1 --mock_db 1 --path /Users/Oscar/dv-in-rust-main/load_generator
```

it will generate output under /perf, unzip the files and check the perf stat

# Nov 27, 2022 - K8s: Instructions on running TPC-W on K8s Cluster and monitoring with dashboard
Up to now, we have containerized each server into a different Docker container. All containers can be deployed separately in a distributed manner on a Kubernetes Cluster. 
```
# To build the Docker Image
% docker build ./ -t systems
% docker build ./load_generator -t load_generator -f load_generator/Dockerfile
```
```
# Wrapper script1: Start the Metrics Service, Dashboard UI, and create user credentials
% ./dashboard_start.sh
# Wrapper script2: Deploy containers to k8s and start the TPC-W workload
% ./k8s_start.sh
```
Please follow the terminal output to access the Dashboard website. Note that the performance metrics need a period of time to display. If you do not want to wait, you can also issue the following commands on terminal:
```
% kubectl top pods
```

## Useful Commands
Use this command to see the exposed port numbers
```
# Use this one on either localhost or dockers to see the associated ports for each container/server inside the container
% sudo lsof -i -P -n | grep o2
```
Below are two commands that can test the reachability between two isolated containers
```
# This command can start a TCP connection listener
% nc -l <port>
# This command can test if the port at IP address is ready to connect
% nc -v -n <IP> <port>
```
