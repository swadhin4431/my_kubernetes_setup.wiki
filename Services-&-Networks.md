expose pod using below command
~~~~
controlplane $ kubectl expose pod nginx-pod --name=nginx-service --port=80 --target-port=80 --type=LoadBalancer
service/nginx-service exposed
controlplane $ kubectl get svc
NAME            TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP      10.96.0.1      <none>        443/TCP        37d
nginx-pod       LoadBalancer   10.99.143.7    <pending>     80:31052/TCP   112s
nginx-service   LoadBalancer   10.106.83.98   <pending>     80:30307/TCP   5s
~~~~