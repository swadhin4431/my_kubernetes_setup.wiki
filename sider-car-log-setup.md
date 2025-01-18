**Context** -
An existing Pod needs to be integrated into the Kubernetes built-in logging architecture (e.g. kubectl logs). Adding a streaming sidecar container is a good and common way to accomplish this requirement.

**Task** -
Add a sidecar container named sidecar, using the busybox image, to the existing Pod big-corp-app. The new sidecar container has to run the following command:

~~~
apiVersion: v1
kind: Pod
metadata:
  name: big-corp-app
  namespace: default
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Pod","metadata":{"annotations":[],"name":"big-corp-app","namespace":"default"},"spec":{"containers":[{"env":[{"name":"LOG_FILENAME","value":"/var/log/big-corp-app.log"}],"image":"1fcert/monitor:latest","name":"monitor"}]}}
  creationTimestamp: "2022-04-25T09:28:34Z"
  resourceVersion: "4464"
  uid: 7b7812a5-a550-4656-8039-d2705c9d3f64
spec:
  volumes:
  - name: logs
    emptyDir: {}
  containers:
  - name: sidecar                                               #
    image: busybox                                              #
    command: ["/bin/sh"]                                        #
    args: ["-c", "tail -n +1 -f /var/log/big-corp-app.log"]     #
    volumeMounts:                                               #
    - name: logs                                                #
      mountPath: /var/log                                       #
  - name: monitor
    image: 1fcert/monitor:latest
    imagePullPolicy: Always
    env:
    - name: LOG_FILENAME
      value: /var/log/big-corp-app.log
    volumeMounts:
    - name: logs
      mountPath: /var/log
  dnsPolicy: ClusterFirst
  enableServiceLinks: true
  nodeName: k8s-node-0
  preemptionPolicy: PreemptLowerPriority
  priority: 0
  restartPolicy: Always
  schedulerName: default-scheduler
  securityContext: {}
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 30
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
status:
  conditions:
  - lastProbeTime: null
    lastTransitionTime: "2022-04-25T09:28:34Z"
    status: "True"
    type: Initialized
  - lastProbeTime: null
    lastTransitionTime: "2022-04-25T09:28:44Z"
    status: "True"
    type: Ready
  - lastProbeTime: null
    lastTransitionTime: "2022-04-25T09:28:44Z"
    status: "True"
    type: ContainersReady
  - lastProbeTime: null
    lastTransitionTime: "2022-04-25T09:28:34Z"
    status: "True"
    type: PodScheduled
  containerStatuses:
  - containerID: docker://1974ce520f4d10a7680ae51ebeaa29b111341ef304360463aacf416dd15bd951

~~~