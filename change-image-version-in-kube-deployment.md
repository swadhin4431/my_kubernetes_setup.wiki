1. kubectl set image deploy/<deployment-name> <container-name>=<image name>
~~~
student-node ~ ➜  k set image  deploy/frontend-wl04 simple-webapp=kodekloud/webapp-color:v2
deployment.apps/frontend-wl04 image updated
~~~

~~~
student-node ~ ➜  k get deploy frontend-wl04 -o yaml | grep -E -i 'image|container|name'
  name: frontend-wl04
  namespace: default
      containers:
      - image: kodekloud/webapp-color:v2
        imagePullPolicy: IfNotPresent
        name: simple-webapp
        - containerPort: 8080
      schedulerName: default-scheduler
~~~

~~~
student-node ~ ➜  k get deploy
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
frontend-wl04   2/2     2            2           6m25s
~~~

~~~
student-node ~ ➜  k rollout restart deploy frontend-wl04
deployment.apps/frontend-wl04 restarted
~~~


~~~
student-node ~ ➜  k get deploy frontend-wl04 -o yaml | grep -E -i 'image|container|name'
  name: frontend-wl04
  namespace: default
      containers:
      - image: kodekloud/webapp-color:v2
        imagePullPolicy: IfNotPresent
        name: simple-webapp
        - containerPort: 8080
      schedulerName: default-scheduler

student-node ~ ➜  k get deploy
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
frontend-wl04   2/2     2            2           6m48s

student-node ~ ➜  curl http://cluster1-node01:30080
<!doctype html>
<title>Hello from Flask</title>
<body style="background: #16a085;"></body>
<div style="color: #e4e4e4;
    text-align:  center;
    height: 90px;
    vertical-align:  middle;">

  <h1>Hello from frontend-wl04-848d9b694f-g9ltw!</h1>


  
  <h2>
    Application Version: v2
  </h2>
  

</div>
~~~