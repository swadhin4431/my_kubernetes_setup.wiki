**Task** -
A Kubernetes worker node, named wk8s-node-0 is in state **NotReady**.
Investigate why this is the case, and perform any appropriate steps to bring the node to a Ready state, ensuring that any changes are made permanent.


solution:

describe the node
if the node status is unknownnodestatus, then
check kubelet status 
tried to restart 
if it is still showing activating , then something is wrong in the node configuration

1. journalctl -u kubelet
2. cd /var/lib/kubelet/ and check the configuration mismatch
3. once found any faulty parameter, remove it or sort it out . then restart the kubelet service to see the effectiveness