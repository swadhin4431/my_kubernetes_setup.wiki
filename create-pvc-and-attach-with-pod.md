## Task -


**Create a new PersistentVolumeClaim**:
* ✑ Name: pv-volume
* ✑ Class: csi-hostpath-sc
* ✑ Capacity: 10Mi

**Create a new Pod which mounts the PersistentVolumeClaim as a volume:**

* ✑ Name: web-server
* ✑ Image: nginx
* ✑ Mount path: /usr/share/nginx/html

**Configure the new Pod to have ReadWriteOnce access on the volume.**
**Finally, using kubectl edit or kubectl patch expand the PersistentVolumeClaim to a capacity of 70Mi and record that change.**


~~~
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pv-volume
spec:
  storageClassName: csi-hostpath-sc
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Mi
~~~

~~~~
student@node-1:~$ kubectl config use-context ok8s
Switched to context "ok8s".

student@node-1:~$ vim pvc.yml

student@node-1:~$ kubectl get pv,pvc
No resources found

student@node-1:~$ kubectl create -f pvc.yml
persistentvolumeclaim/pv-volume created

student@node-1:~$ kubectl get pv,pvc
NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS     AGE
persistentvolume/pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            Delete           Bound    default/pv-volume  csi-hostpath-sc  3s

NAME                              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS     AGE
persistentvolumeclaim/pv-volume   Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            csi-hostpath-sc  3s
~~~~

~~~
apiVersion: v1
kind: Pod
metadata:
  name: web-server
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: pv-volume
  containers:
    - name: web-server
      image: nginx
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
~~~

~~~
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pv-volume
  annotations:
    pv.kubernetes.io/bind-completed: "yes"
    pv.kubernetes.io/bound-by-controller: "yes"
    volume.beta.kubernetes.io/storage-provisioner: hostpath.csi.k8s.io
    volume.kubernetes.io/storage-provisioner: hostpath.csi.k8s.io
  creationTimestamp: "2022-04-25T15:37:42Z"
  finalizers:
    - kubernetes.io/pvc-protection
  resourceVersion: "42412"
  uid: 6b6c71cb-558d-4b47-a0db-3951737097eb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 70Mi                             ###changed to 70Mi
  storageClassName: csi-hostpath-sc
  volumeMode: Filesystem
status:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 10Mi
~~~

~~~
# Check PersistentVolumeClaim (PVC) details
student@node-1:~$ kubectl get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      AGE
pv-volume    Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            csi-hostpath-sc   2m46s

student@node-1:~$ kubectl get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      AGE
pv-volume    Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            csi-hostpath-sc   2m56s

student@node-1:~$ kubectl get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      AGE
pv-volume    Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            csi-hostpath-sc   3m

student@node-1:~$ kubectl get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      AGE
pv-volume    Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   10Mi       RWO            csi-hostpath-sc   3m5s

# Switch context to 'k8s'
student@node-1:~$ kubectl config use-context k8s
Switched to context "k8s".

# Updated PVC details after some time
student@node-1:~$ kubectl get pvc
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      AGE
pv-volume    Bound    pvc-6b6c71cb-558d-4b47-a0db-3951737097eb   70Mi       RWO            csi-hostpath-sc   3m42s

~~~