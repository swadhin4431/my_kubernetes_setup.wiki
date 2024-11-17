1. check kubelet status
~~~
controlplane $ k get no
NAME           STATUS     ROLES           AGE   VERSION
controlplane   Ready      control-plane   10d   v1.31.0
node01         NotReady   <none>          10d   v1.31.0
~~~

2. login to node and see the log status in `/var/log/syslog`
~~~
$ ssh node01
$ cat /var/log/syslog | grep kubelet
Nov 17 06:20:56 node01 kubelet[5402]: Flag --container-runtime-endpoint has been deprecated, This parameter should be set via the config file specified by the Kubelet's --config flag. See https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/ for more information.
Nov 17 06:20:56 node01 kubelet[5402]: Flag --pod-infra-container-image has been deprecated, will be removed in a future release. Image garbage collector will get sandbox image information from CRI.
Nov 17 06:20:56 node01 kubelet[5402]: E1117 06:20:56.525644    5402 run.go:72] "command failed" err="failed to parse kubelet flag: unknown flag: --improve-speed"
~~~

3. now, the issues araised from kubet env file `kubeadm-flags.env` which is present in `/var/lib/kubelet/`
~~~
node01 $ ls
checkpoints  cpu_manager_state  kubeadm-flags.env     pki      plugins_registry  pods
config.yaml  device-plugins     memory_manager_state  plugins  pod-resources
node01 $ cat kubeadm-flags.env 
KUBELET_KUBEADM_ARGS="--container-runtime-endpoint=unix:///var/run/containerd/containerd.sock --pod-infra-container-image=registry.k8s.io/pause:3.10 --improve-speed"
~~~

4. now remove `--improve-speed` parameter from file `kubeadm-flags.env`
~~~
node01 $ cat kubeadm-flags.env 
KUBELET_KUBEADM_ARGS="--container-runtime-endpoint=unix:///var/run/containerd/containerd.sock --pod-infra-container-image=registry.k8s.io/pause:3.10"
~~~

5. restart kubelet service
~~~
node01 $ systemctl restart kubelet
node01 $ systemctl  status  kubelet
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/lib/systemd/system/kubelet.service; enabled; vendor preset: enabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             └─10-kubeadm.conf
     Active: active (running) since Sun 2024-11-17 06:38:53 UTC; 5s ago
       Docs: https://kubernetes.io/docs/
   Main PID: 9984 (kubelet)
      Tasks: 9 (limit: 2338)
     Memory: 24.4M
     CGroup: /system.slice/kubelet.service
             └─9984 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --c>

Nov 17 06:38:54 node01 kubelet[9984]: I1117 06:38:54.350334    9984 reconciler_common.go:245] "operationExecutor.VerifyControllerAttachedVolume >
Nov 17 06:38:54 node01 kubelet[9984]: I1117 06:38:54.350431    9984 reconciler_common.go:245] "operationExecutor.VerifyControllerAttachedVolume >
Nov 17 06:38:54 node01 kubelet[9984]: I1117 06:38:54.350525    9984 reconciler_common.go:245] "operationExecutor.VerifyControllerAttachedVolume 
~~~

6. now, the node became online
~~~
controlplane $ k get no
NAME           STATUS   ROLES           AGE   VERSION
controlplane   Ready    control-plane   10d   v1.31.0
node01         Ready    <none>          10d   v1.31.0
~~~