## Step one: git checkout k8s_with_rust branch, latest commit 

create a new directory "perf" inside "db-in-k8s" folder -> "/Users/spencersun/Desktop/db-in-k8s/perf"

## Step two: build docker images
```
docker build ./ -t systems
docker build ./load_generator -t load_generator -f load_generator/Dockerfile
```

## Step three: Initiate Kubernetes in Docker Desktop. 

<img width="781" alt="Screen Shot 2023-03-24 at 2 10 35 AM" src="https://user-images.githubusercontent.com/64731429/227439127-db62a85f-9f6c-4455-9695-9209bb0fc662.png">    

Has to make sure these two are green before running anything
<img width="61" alt="Screen Shot 2023-03-24 at 2 10 41 AM" src="https://user-images.githubusercontent.com/64731429/227439169-f884ed94-9d63-4563-a6a9-9edfa4095f51.png">

## Step four: Initiate built-in cpu metric server
```
kubectl apply -f k8s/k8s_dashboard/metrics-server.yaml
```
<img width="667" alt="Screen Shot 2023-03-24 at 2 13 18 AM" src="https://user-images.githubusercontent.com/64731429/227440093-9167a745-4961-4d1c-acc1-72d74ec6f2f4.png">

## Step five: Deploy dbproxy & scheduler pods

```
# (以后就不用跑了，第一次跑一遍就好了）
cat k8s/deployment/scheduler-deployment.yaml | sed s+{{path}}+$(pwd)+g > k8s/deployment/scheduler-deployment_tmp.yaml 
```

```
kubectl apply -f k8s/deployment/dbproxy0-deployment.yaml
kubectl apply -f k8s/deployment/scheduler-deployment_tmp.yaml
```

<img width="733" alt="Screen Shot 2023-03-24 at 2 19 46 AM" src="https://user-images.githubusercontent.com/64731429/227441160-750472a4-4d40-4c84-87cb-0b2aab3a0e1b.png">

## Step six: (Optional) 起多个initial DB
假设测试scale down，可以在开始workload之前多起一些dB (例子里为8个），则需要这一步，如果直接从1个db开始scale，则可以跳过这一步

```
kubectl scale statefulsets dbproxy0-deployment --replicas=8 
```
<img width="729" alt="Screen Shot 2023-03-24 at 2 21 59 AM" src="https://user-images.githubusercontent.com/64731429/227441556-c2708503-f7a3-42b1-9832-b9b2479c61e6.png">

## Step seven: Run workload && Initiate HPA
```
kubectl apply -f k8s/deployment/load-generator-deployment.yaml
kubectl apply -f k8s/deployment/dbproxy-hpa.yaml  
```
<img width="773" alt="Screen Shot 2023-03-24 at 2 24 03 AM" src="https://user-images.githubusercontent.com/64731429/227441948-4d48507b-7ddc-42f4-9aa6-50f5594b2b1d.png">

## Step Eight: Minitor HPA

```
kubectl describe hpa
kubectl get hpa
```
<img width="814" alt="Screen Shot 2023-03-24 at 2 25 18 AM" src="https://user-images.githubusercontent.com/64731429/227442171-b7af52d7-2f76-43db-a334-dad7fb65f5e5.png">

或者more conveniently
```
brew install watch
watch -n 1 -d kubectl describe hpa
```
<img width="778" alt="Screen Shot 2023-03-24 at 2 26 31 AM" src="https://user-images.githubusercontent.com/64731429/227442361-d362cc65-cf5b-44dc-9db1-ad263cab905c.png">

## Step nine: clean up
```
kubectl delete -f k8s/deployment
```

<img width="823" alt="Screen Shot 2023-03-24 at 2 33 43 AM" src="https://user-images.githubusercontent.com/64731429/227443647-fb7d4610-1e1e-4b81-a16d-4da237b6a3a5.png">


## 一些可以改的地方：

- k8s/deployment/dbproxy0-deployment.yaml   
第40行：terminationGracePeriodSeconds: 20   
如果电脑卡，或者运行慢，或者load_generator pod会error，就可以增加这个时常到60s （注意要对应改hpa.yaml的periodSecond 到120s）   

- k8s/deployment/load-generator-deployment.yaml   
第12行：command: ["python3", "./launcher.py", "--port", "2077", "--mix", "3", "--range", "0", "200", "--ip", "scheduler-deployment-0.scheduler-service.default.svc.cluster.local", "--mock_db", "--path", "./"]   
可以改mix，和client数量 

- k8s/deployment/dbproxy-hpa.yaml   
第19行：averageUtilization: 95    
hpa 的cpu threshold value   
第26&32行：periodSeconds: 60   
对应scale up 和scale down，每60s，or 120s 检查一次要不要scaleup 还是scaledown   
第25&32行： value: 2   
最多每次issue scaledown 2个dbproxy   