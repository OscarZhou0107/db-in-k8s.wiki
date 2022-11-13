## Replicating DB proxy during runtime (manual scaling)
The goal of this demo is to perform manual scaling by introducing a new database proxy during runtime and connect it into the system. 

Here are the sequence of steps:
> 1. Prior to scheduler start-up, we start 2 db proxies
> 2. Connect the scheduler with the proxy and the sequencer 
> 3. Run the TPC-W client requests 
> 4. In the middle of the execution, we issue 'block' command via the admin port 
> 5. While the scheduler is suspended, we create a new proxy and connect it with the rest of the system
> 6. We issue the 'unblock' command via the admin port to resume execution 
> 7. Once the client requests complete, we review the performance csv files to check correctness


***

**Step 1: Initial set up and connections**

Start the system:

`cargo run 1 --dbproxy`

`cargo run 0 --dbproxy`

`cargo run -- --sequencer`

`cargo run -- --scheduler`

Connect the admin port:

'netcat localhost 9999'

Start the TPC-W client:

`python3 client.py --port 2077 --mix 0 --debug 1 --c_id 0 --ip 127.0.0.1 --mock_db 1 --path ~/Desktop/Capstone/implementation/load_generator`

***

**Step 2: In the middle of the execution**

Issue the block command via admin port:

`block`

Start the new proxy 

`cargo run -- --ipaddr 127.0.0.1:38877 --replicate`

Connect with the new proxy:

`connect`

Issue the unblock command:

`unblock`

***

**Step 3: Check the performance report**

Go to project-dir/perf/, open the most recent folder, and unzip the dbproxy_stats.csv.gz (use the gunzip command on mac).

You should see something like this: 

dbproxy_addr,dbproxy_vn_sum

127.0.0.1:38877,**9050**

127.0.0.1:38875,**9050**

127.0.0.1:38876,**9050**

If the Version Numbers from all three databases is consistent the system is working as expected. 



