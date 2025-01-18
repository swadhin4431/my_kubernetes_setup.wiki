Schedule a pod as follows:
✑ Name: nginx-kusc00401
✑ Image: nginx
✑ Node selector: disk=ssd


~~~
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    resources: {}
  nodeSelector:                            #add this parameter
    disk: ssd                              ### label keys and value
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
~~~
