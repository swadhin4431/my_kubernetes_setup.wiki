## Context -
You have been asked to create a new ClusterRole for a deployment pipeline and bind it to a specific ServiceAccount scoped to a specific namespace.

## Task -
1. Create a new ClusterRole named deployment-clusterrole, which only allows to create the following resource types:

* ✑ Deployment
* ✑ Stateful Set
* ✑ DaemonSet

2. Create a new ServiceAccount named cicd-token in the existing namespace app-team1.
3. Bind the new ClusterRole deployment-clusterrole to the new ServiceAccount cicd-token, limited to the namespace app-team1.

## Solution:

~~~
student@node-1:~$ kubectl config use-context k8s
Switched to context "k8s".

student@node-1:~$ kubectl create clusterrole deployment-clusterrole --verb=create --resource=Deployment,StatefulSet,DaemonSet
clusterrole.rbac.authorization.k8s.io/deployment-clusterrole created

student@node-1:~$ kubectl create sa cicd-token --namespace app-team1
serviceaccount/cicd-token created

student@node-1:~$ kubectl create clusterrolebinding deploy-b --clusterrole=deployment-clusterrole --serviceaccount=app-team1:cicd-token
clusterrolebinding.rbac.authorization.k8s.io/deploy-b created

~~~
