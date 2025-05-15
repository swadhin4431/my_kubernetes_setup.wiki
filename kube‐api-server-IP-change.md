~~~
[root@master-k8-node-01 ~]# crictl ps -a
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
3d4e35a6de532       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   42 seconds ago      Exited              etcd                      12                  4dda8da302bf0       etcd-master-k8-node-01                      kube-system
d931f028375d1       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   3 minutes ago       Exited              kube-apiserver            11                  e94779bc49ba6       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   22 minutes ago      Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   22 minutes ago      Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 ~]# crictl ps -a
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
3d4e35a6de532       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   43 seconds ago      Exited              etcd                      12                  4dda8da302bf0       etcd-master-k8-node-01                      kube-system
d931f028375d1       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   3 minutes ago       Exited              kube-apiserver            11                  e94779bc49ba6       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   22 minutes ago      Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   22 minutes ago      Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 ~]# crictl ps -a
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
3d4e35a6de532       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   44 seconds ago      Exited              etcd                      12                  4dda8da302bf0       etcd-master-k8-node-01                      kube-system
d931f028375d1       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   3 minutes ago       Exited              kube-apiserver            11                  e94779bc49ba6       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   22 minutes ago      Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   22 minutes ago      Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 ~]# crictl ps -a
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
3d4e35a6de532       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   45 seconds ago      Exited              etcd                      12                  4dda8da302bf0       etcd-master-k8-node-01                      kube-system
d931f028375d1       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   3 minutes ago       Exited              kube-apiserver            11                  e94779bc49ba6       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   22 minutes ago      Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   22 minutes ago      Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 ~]# crictl ps -a
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
3d4e35a6de532       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   46 seconds ago      Exited              etcd                      12                  4dda8da302bf0       etcd-master-k8-node-01                      kube-system
d931f028375d1       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   3 minutes ago       Exited              kube-apiserver            11                  e94779bc49ba6       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   22 minutes ago      Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   22 minutes ago      Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 ~]# kubectl get no
E0515 10:07:57.308240    2925 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
E0515 10:08:27.314568    2925 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
^C
[root@master-k8-node-01 ~]# crictl logs d931f028375d1
E0515 10:09:09.730862    3037 log.go:32] "ContainerStatus from runtime service failed" err="rpc error: code = NotFound desc = could not find container \"d931f028375d1\": container with ID starting with d931f028375d1 not found: ID does not exist" containerID="d931f028375d1"
FATA[0000] rpc error: code = NotFound desc = could not find container "d931f028375d1": container with ID starting with d931f028375d1 not found: ID does not exist
[root@master-k8-node-01 ~]# crictl logs 3d4e35a6de532
E0515 10:09:29.888429    3060 log.go:32] "ContainerStatus from runtime service failed" err="rpc error: code = NotFound desc = could not find container \"3d4e35a6de532\": container with ID starting with 3d4e35a6de532 not found: ID does not exist" containerID="3d4e35a6de532"
FATA[0000] rpc error: code = NotFound desc = could not find container "3d4e35a6de532": container with ID starting with 3d4e35a6de532 not found: ID does not exist
[root@master-k8-node-01 ~]# df -kh
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             4.0M     0  4.0M   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                726M  9.7M  716M   2% /run
/dev/mapper/rl-root   48G  5.6G   43G  12% /
/dev/sda1           1014M  425M  590M  42% /boot
/dev/mapper/rl-home  2.4G   50M  2.4G   3% /home
shm                   64M     0   64M   0% /run/containers/storage/overlay-containers/4dda8da302bf005de507d15fb95c1313f81f4350c976a647d0df63a86720f53e/userdata/shm
shm                   64M     0   64M   0% /run/containers/storage/overlay-containers/e94779bc49ba6c3b1ffa59c7688b073cab23aa78b94b183bd8dd98124a993c5e/userdata/shm
shm                   64M     0   64M   0% /run/containers/storage/overlay-containers/701433edd4eb148c952dd8fb628558ca779ccdf7c350a04c28417460bb7855c8/userdata/shm
shm                   64M     0   64M   0% /run/containers/storage/overlay-containers/eb17bb0ffee39066b704afe30b8834e684120ea64c97fec923219fce6a2deec9/userdata/shm
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/a9f4f0fb33fe13174a5a23257bd12d67ed58f4a60255d00a1afcca3e4f67f8db/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/6af9ff9f50f341bea0f5ca2d930737ebdf7e99800e8321a3ea41d75e6310006c/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/8b30b7a1326589c0a25accec2237ed016ea7a10c8aef3f91d92f47032a0e7d27/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/422cec15c1c42a2a3c16d702c96db11132cd5e89a286eac262f4039f8fd1175e/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/96fab62cc63f6d1bd189dfb41a48bb4d584e0daeebd55aee950d50d47a574172/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/aa4b8b64ba40c162876e9a5194651d952dcf50e7d07672b9147fdfba47915790/merged
tmpfs                363M     0  363M   0% /run/user/1000
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/24f2f7b2794c9117eb5e2313767d6451698c8fccc97261762743c16cf96d30bc/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/9ecdc795dfe636a1e5b2aa2da4b77102f292651c87d08b77c9fefc94e1f3ef8c/merged
overlay               48G  5.6G   43G  12% /var/lib/containers/storage/overlay/4e53ff33b0fd77511db4b03c5f9e28a8d806d0812878c29edb88cea98db13bd3/merged
[root@master-k8-node-01 ~]# free -hm
               total        used        free      shared  buff/cache   available
Mem:           3.5Gi       699Mi       2.3Gi       9.0Mi       801Mi       2.9Gi
Swap:             0B          0B          0B
[root@master-k8-node-01 ~]# kubectl get no
E0515 10:59:41.097367    3652 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
E0515 11:00:11.101142    3652 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
E0515 11:00:41.104912    3652 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
E0515 11:01:11.107745    3652 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
E0515 11:01:41.111297    3652 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.14.8:6443/api?timeout=32s\": dial tcp 192.168.14.8:6443: i/o timeout"
Unable to connect to the server: dial tcp 192.168.14.8:6443: i/o timeout
[root@master-k8-node-01 ~]# kubectl get no
^C
[root@master-k8-node-01 ~]# cd /etc/kubernetes/
[root@master-k8-node-01 kubernetes]# ls
admin.conf  controller-manager.conf  kubeadm-config.yaml  kubelet.conf  manifests  pki  scheduler.conf  super-admin.conf
[root@master-k8-node-01 kubernetes]# cd manifests/
[root@master-k8-node-01 manifests]# ls
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
[root@master-k8-node-01 manifests]# cat kube-apiserver.yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubeadm.kubernetes.io/kube-apiserver.advertise-address.endpoint: 192.168.14.8:6443
  creationTimestamp: null
  labels:
    component: kube-apiserver
    tier: control-plane
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
  - command:
    - kube-apiserver
    - --advertise-address=192.168.14.8
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC
    - --client-ca-file=/etc/kubernetes/pki/ca.crt
    - --enable-admission-plugins=NodeRestriction
    - --enable-bootstrap-token-auth=true
    - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=https://127.0.0.1:2379
    - --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt
    - --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key
    - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
    - --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt
    - --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key
    - --requestheader-allowed-names=front-proxy-client
    - --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt
    - --requestheader-extra-headers-prefix=X-Remote-Extra-
    - --requestheader-group-headers=X-Remote-Group
    - --requestheader-username-headers=X-Remote-User
    - --secure-port=6443
    - --service-account-issuer=https://kubernetes.default.svc.cluster.local
    - --service-account-key-file=/etc/kubernetes/pki/sa.pub
    - --service-account-signing-key-file=/etc/kubernetes/pki/sa.key
    - --service-cluster-ip-range=10.96.0.0/12
    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
    image: registry.k8s.io/kube-apiserver:v1.32.3
    imagePullPolicy: IfNotPresent
    livenessProbe:
      failureThreshold: 8
      httpGet:
        host: 192.168.14.8
        path: /livez
        port: 6443
        scheme: HTTPS
      initialDelaySeconds: 10
      periodSeconds: 10
      timeoutSeconds: 15
    name: kube-apiserver
    readinessProbe:
      failureThreshold: 3
      httpGet:
        host: 192.168.14.8
        path: /readyz
        port: 6443
        scheme: HTTPS
      periodSeconds: 1
      timeoutSeconds: 15
    resources:
      requests:
        cpu: 250m
    startupProbe:
      failureThreshold: 24
      httpGet:
        host: 192.168.14.8
        path: /livez
        port: 6443
        scheme: HTTPS
      initialDelaySeconds: 10
      periodSeconds: 10
      timeoutSeconds: 15
    volumeMounts:
    - mountPath: /etc/ssl/certs
      name: ca-certs
      readOnly: true
    - mountPath: /etc/pki/ca-trust
      name: etc-pki-ca-trust
      readOnly: true
    - mountPath: /etc/pki/tls/certs
      name: etc-pki-tls-certs
      readOnly: true
    - mountPath: /etc/kubernetes/pki
      name: k8s-certs
      readOnly: true
  hostNetwork: true
  priority: 2000001000
  priorityClassName: system-node-critical
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  volumes:
  - hostPath:
      path: /etc/ssl/certs
      type: DirectoryOrCreate
    name: ca-certs
  - hostPath:
      path: /etc/pki/ca-trust
      type: DirectoryOrCreate
    name: etc-pki-ca-trust
  - hostPath:
      path: /etc/pki/tls/certs
      type: DirectoryOrCreate
    name: etc-pki-tls-certs
  - hostPath:
      path: /etc/kubernetes/pki
      type: DirectoryOrCreate
    name: k8s-certs
status: {}
[root@master-k8-node-01 manifests]# systemctl stop kubelet
[root@master-k8-node-01 manifests]# systemctl status kubelet
○ kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: inactive (dead) since Thu 2025-05-15 11:33:32 IST; 5s ago
   Duration: 1h 26min 33.672s
       Docs: https://kubernetes.io/docs/
    Process: 2805 ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS (code=exited, status=0/SUCCESS)
   Main PID: 2805 (code=exited, status=0/SUCCESS)
        CPU: 2min 13.701s

May 15 11:33:22 master-k8-node-01 kubelet[2805]: E0515 11:33:22.684928    2805 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 11:33:26 master-k8-node-01 kubelet[2805]: E0515 11:33:26.310804    2805 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:26 master-k8-node-01 kubelet[2805]: I0515 11:33:26.311236    2805 scope.go:117] "RemoveContainer" containerID="4c7019635a9beba8a9f66ac09279f07439f44ca52e96292836af3c9110edf288"
May 15 11:33:26 master-k8-node-01 kubelet[2805]: E0515 11:33:26.312193    2805 pod_workers.go:1301] "Error syncing pod, skipping" err="failed to \"StartContainer\" for \"kube-apiserver\" with CrashLoopBackOff: >
May 15 11:33:28 master-k8-node-01 kubelet[2805]: I0515 11:33:28.794414    2805 kubelet_node_status.go:75] "Attempting to register node" node="master-k8-node-01"
May 15 11:33:30 master-k8-node-01 kubelet[2805]: E0515 11:33:30.047740    2805 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 11:33:32 master-k8-node-01 systemd[1]: Stopping kubelet: The Kubernetes Node Agent...
May 15 11:33:32 master-k8-node-01 systemd[1]: kubelet.service: Deactivated successfully.
May 15 11:33:32 master-k8-node-01 systemd[1]: Stopped kubelet: The Kubernetes Node Agent.
May 15 11:33:32 master-k8-node-01 systemd[1]: kubelet.service: Consumed 2min 13.701s CPU time.

[root@master-k8-node-01 manifests]# systemctl start kubelet
[root@master-k8-node-01 manifests]# systemctl status kubelet
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: active (running) since Thu 2025-05-15 11:33:50 IST; 1s ago
       Docs: https://kubernetes.io/docs/
   Main PID: 4028 (kubelet)
      Tasks: 13 (limit: 22938)
     Memory: 26.5M
        CPU: 533ms
     CGroup: /system.slice/kubelet.service
             └─4028 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --container-runtime-endpoint=un>

May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.940340    4028 eviction_manager.go:189] "Eviction manager: starting control loop"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.940425    4028 container_log_manager.go:189] "Initializing container log rotate workers" workers=1 monitorPeriod="10s"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.942910    4028 plugin_manager.go:118] "Starting Kubelet Plugin Manager"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: E0515 11:33:50.945313    4028 eviction_manager.go:267] "eviction manager: failed to check if we have separate container filesystem. Ignoring." err="non-existent >
May 15 11:33:50 master-k8-node-01 kubelet[4028]: E0515 11:33:50.945633    4028 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.027864    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.037693    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: I0515 11:33:51.045989    4028 kubelet_node_status.go:75] "Attempting to register node" node="master-k8-node-01"
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.046309    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.055622    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
 ESCOC











config=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --container-runtime-endpoint=unix:///var/run/crio/crio.sock --pod-infra-container-image=registry.k8s.io/pause:3.10

Eviction manager: starting control loop"
89] "Initializing container log rotate workers" workers=1 monitorPeriod="10s"
arting Kubelet Plugin Manager"
eviction manager: failed to check if we have separate container filesystem. Ignoring." err="non-existent label \"crio-containers\""
Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" not found"
to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" not found" node="master-k8-node-01"
to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" not found" node="master-k8-node-01"
 "Attempting to register node" node="master-k8-node-01"
to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" not found" node="master-k8-node-01"
to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" not found" node="master-k8-node-01"
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
 ESCOD
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: active (running) since Thu 2025-05-15 11:33:50 IST; 1s ago
       Docs: https://kubernetes.io/docs/
   Main PID: 4028 (kubelet)
      Tasks: 13 (limit: 22938)
     Memory: 26.5M
        CPU: 533ms
     CGroup: /system.slice/kubelet.service
             └─4028 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --container-runtime-endpoint=un>

May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.940340    4028 eviction_manager.go:189] "Eviction manager: starting control loop"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.940425    4028 container_log_manager.go:189] "Initializing container log rotate workers" workers=1 monitorPeriod="10s"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: I0515 11:33:50.942910    4028 plugin_manager.go:118] "Starting Kubelet Plugin Manager"
May 15 11:33:50 master-k8-node-01 kubelet[4028]: E0515 11:33:50.945313    4028 eviction_manager.go:267] "eviction manager: failed to check if we have separate container filesystem. Ignoring." err="non-existent >
May 15 11:33:50 master-k8-node-01 kubelet[4028]: E0515 11:33:50.945633    4028 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.027864    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.037693    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: I0515 11:33:51.045989    4028 kubelet_node_status.go:75] "Attempting to register node" node="master-k8-node-01"
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.046309    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:33:51 master-k8-node-01 kubelet[4028]: E0515 11:33:51.055622    4028 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~

[root@master-k8-node-01 manifests]# jounalctl -u kubelet
-bash: jounalctl: command not found
[root@master-k8-node-01 manifests]# journalctl -u kubelet
May 15 09:42:42 master-k8-node-01 systemd[1]: Started kubelet: The Kubernetes Node Agent.
May 15 09:43:29 master-k8-node-01 kubelet[1747]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file specified by the Kubelet's --config flag. See https://kub>
May 15 09:43:29 master-k8-node-01 kubelet[1747]: Flag --pod-infra-container-image has been deprecated, will be removed in 1.35. Image garbage collector will get sandbox image information from CRI.
May 15 09:43:29 master-k8-node-01 kubelet[1747]: I0515 09:43:29.238216    1747 server.go:215] "--pod-infra-container-image will not be pruned by the image garbage collector in kubelet and should also be set in >
May 15 09:43:30 master-k8-node-01 kubelet[1747]: I0515 09:43:30.619499    1747 server.go:520] "Kubelet version" kubeletVersion="v1.32.3"
May 15 09:43:30 master-k8-node-01 kubelet[1747]: I0515 09:43:30.619609    1747 server.go:522] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
May 15 09:43:30 master-k8-node-01 kubelet[1747]: I0515 09:43:30.700606    1747 server.go:954] "Client rotation is on, will bootstrap in background"
May 15 09:43:30 master-k8-node-01 kubelet[1747]: I0515 09:43:30.791029    1747 certificate_store.go:130] Loading cert/key pair from "/var/lib/kubelet/pki/kubelet-client-current.pem".
May 15 09:43:32 master-k8-node-01 kubelet[1747]: I0515 09:43:32.455795    1747 dynamic_cafile_content.go:161] "Starting controller" name="client-ca-bundle::/etc/kubernetes/pki/ca.crt"
May 15 09:43:34 master-k8-node-01 kubelet[1747]: I0515 09:43:34.449539    1747 server.go:1444] "Using cgroup driver setting received from the CRI runtime" cgroupDriver="systemd"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.184045    1747 server.go:772] "--cgroups-per-qos enabled, but --cgroup-root was not specified.  defaulting to /"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.187339    1747 container_manager_linux.go:268] "Container manager verified user specified cgroup-root exists" cgroupRoot=[]
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.187517    1747 container_manager_linux.go:273] "Creating Container Manager object based on Node Config" nodeConfig={"NodeName":"master-k8-node-01">
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.188407    1747 topology_manager.go:138] "Creating topology manager with none policy"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.188439    1747 container_manager_linux.go:304] "Creating device plugin manager"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.189056    1747 state_mem.go:36] "Initialized new in-memory state store"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.696870    1747 kubelet.go:446] "Attempting to sync node with API server"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.697110    1747 kubelet.go:341] "Adding static pod path" path="/etc/kubernetes/manifests"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.697300    1747 kubelet.go:352] "Adding apiserver pod source"
May 15 09:43:35 master-k8-node-01 kubelet[1747]: I0515 09:43:35.697417    1747 apiserver.go:42] "Waiting for node sync before watching apiserver pods"
May 15 09:43:37 master-k8-node-01 kubelet[1747]: I0515 09:43:37.664624    1747 kuberuntime_manager.go:269] "Container runtime initialized" containerRuntime="cri-o" version="1.30.10" apiVersion="v1"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.410901    1747 kubelet.go:890] "Not starting ClusterTrustBundle informer because we are in static kubelet mode"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.468337    1747 watchdog_linux.go:99] "Systemd watchdog is not enabled"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.468600    1747 server.go:1287] "Started kubelet"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.651207    1747 server.go:169] "Starting to listen" address="0.0.0.0" port=10250
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.638025    1747 ratelimit.go:55] "Setting rate limiting for endpoint" service="podresources" qps=100 burstTokens=10
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.697386    1747 server.go:243] "Starting to serve the podresources API" endpoint="unix:/var/lib/kubelet/pod-resources/kubelet.sock"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.726539    1747 fs_resource_analyzer.go:67] "Starting FS ResourceAnalyzer"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.728954    1747 dynamic_serving_content.go:135] "Starting controller" name="kubelet-server-cert-files::/var/lib/kubelet/pki/kubelet.crt::/var/lib/k>
May 15 09:43:38 master-k8-node-01 kubelet[1747]: I0515 09:43:38.818094    1747 volume_manager.go:297] "Starting Kubelet Volume Manager"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: E0515 09:43:38.821215    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:38 master-k8-node-01 kubelet[1747]: E0515 09:43:38.921702    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.303957    1747 desired_state_of_world_populator.go:149] "Desired state populator starts to run"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.324311    1747 reconciler.go:26] "Reconciler: start to sync state"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.461292    1747 server.go:479] "Adding debug handlers to kubelet server"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: E0515 09:43:39.023071    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: E0515 09:43:39.573056    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.622433    1747 factory.go:221] Registration of the systemd container factory successfully
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.625756    1747 factory.go:221] Registration of the crio container factory successfully
May 15 09:43:39 master-k8-node-01 kubelet[1747]: I0515 09:43:39.628512    1747 factory.go:221] Registration of the containerd container factory successfully
May 15 09:43:39 master-k8-node-01 kubelet[1747]: E0515 09:43:39.680246    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.019442    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.156304    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.268396    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.270210    1747 cpu_manager.go:221] "Starting CPU manager" policy="none"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.270529    1747 cpu_manager.go:222] "Reconciling" reconcilePeriod="10s"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.270593    1747 state_mem.go:36] "Initialized new in-memory state store"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.368481    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.375071    1747 state_mem.go:88] "Updated default CPUSet" cpuSet=""
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.375146    1747 state_mem.go:96] "Updated CPUSet assignments" assignments={}
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.375243    1747 policy_none.go:49] "None policy: Start"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.376001    1747 memory_manager.go:186] "Starting memorymanager" policy="None"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.376506    1747 state_mem.go:35] "Initializing new in-memory state store"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.459644    1747 state_mem.go:75] "Updated machine memory state"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.470286    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.570881    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.671258    1747 kubelet_node_status.go:466] "Error getting the current node from lister" err="node \"master-k8-node-01\" not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.730174    1747 manager.go:519] "Failed to read data from checkpoint" checkpoint="kubelet_internal_checkpoint" err="checkpoint is not found"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.731849    1747 eviction_manager.go:189] "Eviction manager: starting control loop"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.732041    1747 container_log_manager.go:189] "Initializing container log rotate workers" workers=1 monitorPeriod="10s"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.733980    1747 plugin_manager.go:118] "Starting Kubelet Plugin Manager"
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.738955    1747 eviction_manager.go:267] "eviction manager: failed to check if we have separate container filesystem. Ignoring." err="non-existent >
May 15 09:43:40 master-k8-node-01 kubelet[1747]: E0515 09:43:40.739256    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:43:40 master-k8-node-01 kubelet[1747]: I0515 09:43:40.846770    1747 kubelet_node_status.go:75] "Attempting to register node" node="master-k8-node-01"
May 15 09:43:41 master-k8-node-01 kubelet[1747]: I0515 09:43:41.975434    1747 kubelet_network_linux.go:50] "Initialized iptables rules." protocol="IPv4"
May 15 09:43:42 master-k8-node-01 kubelet[1747]: I0515 09:43:42.192687    1747 kubelet_network_linux.go:50] "Initialized iptables rules." protocol="IPv6"
May 15 09:43:42 master-k8-node-01 kubelet[1747]: I0515 09:43:42.192946    1747 status_manager.go:227] "Starting to sync pod status with apiserver"
May 15 09:43:42 master-k8-node-01 kubelet[1747]: I0515 09:43:42.193072    1747 watchdog_linux.go:127] "Systemd watchdog is not enabled or the interval is invalid, so health checking will not be started."
May 15 09:43:42 master-k8-node-01 kubelet[1747]: I0515 09:43:42.193138    1747 kubelet.go:2382] "Starting kubelet main sync loop"
May 15 09:43:42 master-k8-node-01 kubelet[1747]: E0515 09:43:42.193338    1747 kubelet.go:2406] "Skipping pod synchronization" err="PLEG is not healthy: pleg has yet to be successful"
May 15 09:43:42 master-k8-node-01 kubelet[1747]: E0515 09:43:42.373879    1747 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 09:43:42 master-k8-node-01 kubelet[1747]: E0515 09:43:42.407447    1747 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 09:43:42 master-k8-node-01 kubelet[1747]: E0515 09:43:42.477404    1747 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 09:43:42 master-k8-node-01 kubelet[1747]: E0515 09:43:42.493162    1747 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 09:43:48 master-k8-node-01 kubelet[1747]: E0515 09:43:48.820748    1747 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 09:43:50 master-k8-node-01 kubelet[1747]: E0515 09:43:50.740246    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:43:59 master-k8-node-01 kubelet[1747]: E0515 09:43:59.023157    1747 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 09:44:00 master-k8-node-01 kubelet[1747]: E0515 09:44:00.740962    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:44:05 master-k8-node-01 kubelet[1747]: W0515 09:44:05.963557    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Node: Get "https://192.168.14.8:6443/api/v1/nodes?f>
May 15 09:44:05 master-k8-node-01 kubelet[1747]: E0515 09:44:05.964852    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Node: failed to list *v1.No>
May 15 09:44:06 master-k8-node-01 kubelet[1747]: W0515 09:44:06.960627    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Service: Get "https://192.168.14.8:6443/api/v1/serv>
May 15 09:44:06 master-k8-node-01 kubelet[1747]: E0515 09:44:06.960825    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Service: failed to list *v1>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: W0515 09:44:09.308529    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.CSIDriver: Get "https://192.168.14.8:6443/apis/stor>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: E0515 09:44:09.308993    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.CSIDriver: failed to list *>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: E0515 09:44:09.426184    1747 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427144    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etcd-data\" (UniqueName: \"kuberne>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427376    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etc-pki-ca-trust\" (UniqueName: \">
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427410    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etc-pki-tls-certs\" (UniqueName: \>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427436    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etc-pki-ca-trust\" (UniqueName: \">
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427463    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"kubeconfig\" (UniqueName: \"kubern>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427486    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"k8s-certs\" (UniqueName: \"kuberne>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427511    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"kubeconfig\" (UniqueName: \"kubern>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427533    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etcd-certs\" (UniqueName: \"kubern>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427553    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"ca-certs\" (UniqueName: \"kubernet>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427575    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"k8s-certs\" (UniqueName: \"kuberne>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427598    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"ca-certs\" (UniqueName: \"kubernet>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427614    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etc-pki-tls-certs\" (UniqueName: \>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: I0515 09:44:09.427629    1747 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"flexvolume-dir\" (UniqueName: \"ku>
May 15 09:44:09 master-k8-node-01 kubelet[1747]: E0515 09:44:09.470679    1747 event.go:368] "Unable to write event (may retry after sleeping)" err="Post \"https://192.168.14.8:6443/api/v1/namespaces/default/ev>
May 15 09:44:10 master-k8-node-01 kubelet[1747]: E0515 09:44:10.741503    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:44:10 master-k8-node-01 kubelet[1747]: E0515 09:44:10.852051    1747 kubelet_node_status.go:107] "Unable to register node with API server" err="Post \"https://192.168.14.8:6443/api/v1/nodes\": dial tc>
May 15 09:44:11 master-k8-node-01 kubelet[1747]: I0515 09:44:11.067637    1747 kubelet_node_status.go:75] "Attempting to register node" node="master-k8-node-01"
May 15 09:44:12 master-k8-node-01 kubelet[1747]: W0515 09:44:12.195966    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.RuntimeClass: Get "https://192.168.14.8:6443/apis/n>
May 15 09:44:12 master-k8-node-01 kubelet[1747]: E0515 09:44:12.196143    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.RuntimeClass: failed to lis>
May 15 09:44:20 master-k8-node-01 kubelet[1747]: E0515 09:44:20.229230    1747 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 09:44:20 master-k8-node-01 kubelet[1747]: E0515 09:44:20.741759    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:44:30 master-k8-node-01 kubelet[1747]: E0515 09:44:30.743952    1747 eviction_manager.go:292] "Eviction manager: failed to get summary stats" err="failed to get node info: node \"master-k8-node-01\" n>
May 15 09:44:31 master-k8-node-01 kubelet[1747]: E0515 09:44:31.846631    1747 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.14.8:6443/apis/coordination.k8s.io/v1/nam>
May 15 09:44:36 master-k8-node-01 kubelet[1747]: W0515 09:44:36.817046    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Node: Get "https://192.168.14.8:6443/api/v1/nodes?f>
May 15 09:44:36 master-k8-node-01 kubelet[1747]: E0515 09:44:36.817211    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Node: failed to list *v1.No>
May 15 09:44:38 master-k8-node-01 kubelet[1747]: W0515 09:44:38.428010    1747 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Service: Get "https://192.168.14.8:6443/api/v1/serv>
May 15 09:44:38 master-k8-node-01 kubelet[1747]: E0515 09:44:38.428097    1747 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Service: failed to list *v1>

[root@master-k8-node-01 manifests]# netstat -tunlp | grep -i 6443
[root@master-k8-node-01 manifests]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:02:be:5b brd ff:ff:ff:ff:ff:ff
    altname enp2s1
    inet 192.168.31.120/24 brd 192.168.31.255 scope global dynamic noprefixroute ens33
       valid_lft 21737sec preferred_lft 21737sec
    inet6 2409:40e2:10c5:4ba7:20c:29ff:fe02:be5b/64 scope global dynamic noprefixroute
       valid_lft 21038sec preferred_lft 21038sec
    inet6 fe80::20c:29ff:fe02:be5b/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 06:f7:20:e2:fc:df brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
[root@master-k8-node-01 manifests]# ls
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
[root@master-k8-node-01 manifests]# vi kube-apiserver.yaml
[root@master-k8-node-01 manifests]# cat etcd.yaml | grep -i 192.168
    kubeadm.kubernetes.io/etcd.advertise-client-urls: https://192.168.14.8:2379
    - --advertise-client-urls=https://192.168.14.8:2379
    - --initial-advertise-peer-urls=https://192.168.14.8:2380
    - --initial-cluster=master-k8-node-01=https://192.168.14.8:2380
    - --listen-client-urls=https://127.0.0.1:2379,https://192.168.14.8:2379
    - --listen-peer-urls=https://192.168.14.8:2380
[root@master-k8-node-01 manifests]# sed -i s/192.168.14.8/192.168.31.120/g etcd.yaml
[root@master-k8-node-01 manifests]# cat etcd.yaml | grep -i 192.168
    kubeadm.kubernetes.io/etcd.advertise-client-urls: https://192.168.31.120:2379
    - --advertise-client-urls=https://192.168.31.120:2379
    - --initial-advertise-peer-urls=https://192.168.31.120:2380
    - --initial-cluster=master-k8-node-01=https://192.168.31.120:2380
    - --listen-client-urls=https://127.0.0.1:2379,https://192.168.31.120:2379
    - --listen-peer-urls=https://192.168.31.120:2380
[root@master-k8-node-01 manifests]# ls
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
[root@master-k8-node-01 manifests]# cat ../admin.conf | grep -i 192.168.
    server: https://192.168.14.8:6443
[root@master-k8-node-01 manifests]# sed -i s/192.168.14.8/192.168.31.120/g ../admin.conf
[root@master-k8-node-01 manifests]# cat ../admin.conf | grep -i 192.168.
    server: https://192.168.31.120:6443
[root@master-k8-node-01 manifests]# cd ..
[root@master-k8-node-01 kubernetes]# ls
admin.conf  controller-manager.conf  kubeadm-config.yaml  kubelet.conf  manifests  pki  scheduler.conf  super-admin.conf
[root@master-k8-node-01 kubernetes]# cat kubelet.conf| grep -i 192.168.
    server: https://192.168.14.8:6443
[root@master-k8-node-01 kubernetes]# sed -i s/192.168.14.8/192.168.31.120/g  kubelet.conf
[root@master-k8-node-01 kubernetes]# cat kubelet.conf| grep -i 192.168.
    server: https://192.168.31.120:6443
[root@master-k8-node-01 kubernetes]# cat /root/.kube/config | grep -i 192.168
    server: https://192.168.14.8:6443
[root@master-k8-node-01 kubernetes]# sed -i s/192.168.14.8/192.168.31.120/g  /root/.kube/config
[root@master-k8-node-01 kubernetes]# cat /root/.kube/config | grep -i 192.168
    server: https://192.168.31.120:6443
[root@master-k8-node-01 kubernetes]# systemctl restart kubelet
[root@master-k8-node-01 kubernetes]# systemctl status kubelet
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: active (running) since Thu 2025-05-15 11:42:57 IST; 10s ago
       Docs: https://kubernetes.io/docs/
   Main PID: 4335 (kubelet)
      Tasks: 13 (limit: 22938)
     Memory: 32.8M
        CPU: 1.293s
     CGroup: /system.slice/kubelet.service
             └─4335 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --container-runtime-endpoint=un>

May 15 11:43:05 master-k8-node-01 kubelet[4335]: E0515 11:43:05.080017    4335 kubelet.go:3190] "No need to create a mirror pod, since failed to get node info from the cluster" err="node \"master-k8-node-01\" n>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: W0515 11:43:05.154770    4335 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Node: Get "https://192.168.31.120:6443/api/v1/nodes>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: E0515 11:43:05.155043    4335 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Node: failed to list *v1.No>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: W0515 11:43:05.417291    4335 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.CSIDriver: Get "https://192.168.31.120:6443/apis/st>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: E0515 11:43:05.418202    4335 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.CSIDriver: failed to list *>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: W0515 11:43:05.618573    4335 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.RuntimeClass: Get "https://192.168.31.120:6443/apis>
May 15 11:43:05 master-k8-node-01 kubelet[4335]: E0515 11:43:05.618886    4335 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.RuntimeClass: failed to lis>
May 15 11:43:06 master-k8-node-01 kubelet[4335]: E0515 11:43:06.328143    4335 event.go:368] "Unable to write event (may retry after sleeping)" err="Post \"https://192.168.31.120:6443/api/v1/namespaces/default/>
May 15 11:43:06 master-k8-node-01 kubelet[4335]: W0515 11:43:06.385332    4335 reflector.go:569] k8s.io/client-go/informers/factory.go:160: failed to list *v1.Service: Get "https://192.168.31.120:6443/api/v1/se>
May 15 11:43:06 master-k8-node-01 kubelet[4335]: E0515 11:43:06.385465    4335 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/informers/factory.go:160: Failed to watch *v1.Service: failed to list *v1>

[root@master-k8-node-01 kubernetes]# crictl ps
CONTAINER           IMAGE                                                              CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                         NAMESPACE
469dc2a1d4597       a9e7e6b294baf1695fccb862d956c5d3ad8510e1e4ca1535f35dc09f247abbfc   18 seconds ago      Running             etcd                      0                   103e47a2fb2a7       etcd-master-k8-node-01                      kube-system
c6f37029b4fcf       f8bdc4cfa0651e2d7edb4678d2b90129aef82a19249b37dc8d4705e8bd604295   18 seconds ago      Running             kube-apiserver            0                   8c9e00cd95ac3       kube-apiserver-master-k8-node-01            kube-system
2a541048d3207       b4260bf5078ab1b01dd05fb05015fc436b7100b7b9b5ea738e247a86008b16b8   2 hours ago         Running             kube-scheduler            5                   eb17bb0ffee39       kube-scheduler-master-k8-node-01            kube-system
72df8ae554c0d       085818208a5213f37ef6d103caaf8e1e243816a614eb5b87a98bfffe79c687b5   2 hours ago         Running             kube-controller-manager   5                   701433edd4eb1       kube-controller-manager-master-k8-node-01   kube-system
[root@master-k8-node-01 kubernetes]# kubectl get no
E0515 11:43:26.802268    4411 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.31.120:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120"
E0515 11:43:26.816357    4411 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.31.120:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120"
E0515 11:43:26.827811    4411 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.31.120:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120"
E0515 11:43:26.843927    4411 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.31.120:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120"
E0515 11:43:26.856301    4411 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://192.168.31.120:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120"
Unable to connect to the server: tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 192.168.14.8, not 192.168.31.120
[root@master-k8-node-01 kubernetes]#
[root@master-k8-node-01 kubernetes]#
[root@master-k8-node-01 kubernetes]#
[root@master-k8-node-01 kubernetes]#
[root@master-k8-node-01 kubernetes]#
[root@master-k8-node-01 kubernetes]# kubeadm --help


    ┌──────────────────────────────────────────────────────────┐
    │ KUBEADM                                                  │
    │ Easily bootstrap a secure Kubernetes cluster             │
    │                                                          │
    │ Please give us feedback at:                              │
    │ https://github.com/kubernetes/kubeadm/issues             │
    └──────────────────────────────────────────────────────────┘

Example usage:

    Create a two-machine cluster with one control-plane node
    (which controls the cluster), and one worker node
    (where your workloads, like Pods and Deployments run).

    ┌──────────────────────────────────────────────────────────┐
    │ On the first machine:                                    │
    ├──────────────────────────────────────────────────────────┤
    │ control-plane# kubeadm init                              │
    └──────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────────┐
    │ On the second machine:                                   │
    ├──────────────────────────────────────────────────────────┤
    │ worker# kubeadm join <arguments-returned-from-init>      │
    └──────────────────────────────────────────────────────────┘

    You can then repeat the second step on as many other machines as you like.

Usage:
  kubeadm [command]

Available Commands:
  certs       Commands related to handling Kubernetes certificates
  completion  Output shell completion code for the specified shell (bash or zsh)
  config      Manage configuration for a kubeadm cluster persisted in a ConfigMap in the cluster
  help        Help about any command
  init        Run this command in order to set up the Kubernetes control plane
  join        Run this on any machine you wish to join an existing cluster
  kubeconfig  Kubeconfig file utilities
  reset       Performs a best effort revert of changes made to this host by 'kubeadm init' or 'kubeadm join'
  token       Manage bootstrap tokens
  upgrade     Upgrade your cluster smoothly to a newer version with this command
  version     Print the version of kubeadm

Flags:
      --add-dir-header   If true, adds the file directory to the header of the log messages
  -h, --help             help for kubeadm
      --rootfs string    The path to the 'real' host root filesystem. This will cause kubeadm to chroot into the provided path.
      --skip-headers     If true, avoid header prefixes in the log messages
  -v, --v Level          number for the log level verbosity

Additional help topics:
  kubeadm alpha      Kubeadm experimental sub-commands

Use "kubeadm [command] --help" for more information about a command.
[root@master-k8-node-01 kubernetes]# kubeadm certs
Commands related to handling Kubernetes certificates

Usage:
  kubeadm certs [flags]
  kubeadm certs [command]

Aliases:
  certs, certificates

Available Commands:
  certificate-key  Generate certificate keys
  check-expiration Check certificates expiration for a Kubernetes cluster
  generate-csr     Generate keys and certificate signing requests
  renew            Renew certificates for a Kubernetes cluster

Flags:
  -h, --help   help for certs

Global Flags:
      --add-dir-header   If true, adds the file directory to the header of the log messages
      --rootfs string    The path to the 'real' host root filesystem. This will cause kubeadm to chroot into the provided path.
      --skip-headers     If true, avoid header prefixes in the log messages
  -v, --v Level          number for the log level verbosity

Use "kubeadm certs [command] --help" for more information about a command.

error: subcommand is required
To see the stack trace of this error execute with --v=5 or higher
[root@master-k8-node-01 kubernetes]# kubeadm certs check-expiration
[check-expiration] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[check-expiration] Use 'kubeadm init phase upload-config --config your-config.yaml' to re-upload it.
[check-expiration] Error reading configuration from the Cluster. Falling back to default configuration

CERTIFICATE                EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf                 Mar 15, 2026 13:25 UTC   304d            ca                      no
apiserver                  Mar 15, 2026 13:25 UTC   304d            ca                      no
apiserver-etcd-client      Mar 15, 2026 13:25 UTC   304d            etcd-ca                 no
apiserver-kubelet-client   Mar 15, 2026 13:25 UTC   304d            ca                      no
controller-manager.conf    Mar 15, 2026 13:25 UTC   304d            ca                      no
etcd-healthcheck-client    Mar 15, 2026 13:25 UTC   304d            etcd-ca                 no
etcd-peer                  Mar 15, 2026 13:25 UTC   304d            etcd-ca                 no
etcd-server                Mar 15, 2026 13:25 UTC   304d            etcd-ca                 no
front-proxy-client         Mar 15, 2026 13:25 UTC   304d            front-proxy-ca          no
scheduler.conf             Mar 15, 2026 13:25 UTC   304d            ca                      no
super-admin.conf           Mar 15, 2026 13:25 UTC   304d            ca                      no

CERTIFICATE AUTHORITY   EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
ca                      Mar 13, 2035 13:25 UTC   9y              no
etcd-ca                 Mar 13, 2035 13:25 UTC   9y              no
front-proxy-ca          Mar 13, 2035 13:25 UTC   9y              no
[root@master-k8-node-01 kubernetes]# kubeadm certs check-expiration^C
[root@master-k8-node-01 kubernetes]# mv /etc/kubernetes/pki/apiserver.{crt,key} ~/
[root@master-k8-node-01 kubernetes]# kubeadm init phase certs apiserver --apiserver-advertise-address 192.168.31.120 --apiserver-cert-extra-sans 192.168.14.8
I0515 12:12:28.832094    4526 version.go:261] remote version is much newer: v1.33.0; falling back to: stable-1.32
[certs] Generating "apiserver" certificate and key
[certs] apiserver serving cert is signed for DNS names [kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local master-k8-node-01] and IPs [10.96.0.1 192.168.31.120 192.168.14.8]
[root@master-k8-node-01 kubernetes]# mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
[root@master-k8-node-01 kubernetes]# sleep 10
[root@master-k8-node-01 kubernetes]# ^[[200~mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/~^C
[root@master-k8-node-01 kubernetes]# mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
[root@master-k8-node-01 kubernetes]# kubectl get no
NAME                STATUS   ROLES           AGE   VERSION
master-k8-node-01   Ready    control-plane   60d   v1.32.3
worker-k8-node-01   Ready    <none>          59d   v1.32.3
worker-k8-node-02   Ready    <none>          59d   v1.32.3
[root@master-k8-node-01 kubernetes]#
~~~