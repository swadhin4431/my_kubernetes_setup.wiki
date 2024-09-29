when the certificate will expire, the kubectl will unable to retrieve the objects
~~~~
[root@k8-rook-ceph-1 ~]# kubectl get no
E0903 06:05:35.052993  978516 memcache.go:265] couldn't get current server API group list: Get "https://192.168.99.240:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
E0903 06:05:35.056841  978516 memcache.go:265] couldn't get current server API group list: Get "https://192.168.99.240:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
E0903 06:05:35.060629  978516 memcache.go:265] couldn't get current server API group list: Get "https://192.168.99.240:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
E0903 06:05:35.063947  978516 memcache.go:265] couldn't get current server API group list: Get "https://192.168.99.240:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
E0903 06:05:35.067284  978516 memcache.go:265] couldn't get current server API group list: Get "https://192.168.99.240:6443/api?timeout=32s": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
Unable to connect to the server: tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2024-09-03T06:05:35Z is after 2024-08-25T13:42:32Z
~~~~

my current /root/.kube/config .which is expired currently
~~~
[root@k8-rook-ceph-1 .kube]# cat config
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURCVENDQWUyZ0F3SUJBZ0lJZUJURVg4bWxUeFl3RFFZSktvWklodmNOQVFFTEJRQXdGVEVUTUJFR0ExVUUKQXhNS2EzVmlaWEp1WlhSbGN6QWVGdzB5TXpBNE1qWXhNek0zTXpKYUZ3MHpNekE0TWpNeE16UXlNekphTUJVeApFekFSQmdOVkJBTVRDbXQxWW1WeWJtVjBaWE13Z2dFaU1BMEdDU3FHU0liM0RRRUJBUVVBQTRJQkR3QXdnZ0VLCkFvSUJBUURCZ094UFAxZXpjVGU0ck12S3gwZ3JWaDdjOWt3YnJvMVF1ZEpGbFd0VkdIYXdMODROKzBxMUNiNCsKRFBSaFBsemthSVBmL2xaRjVvR0owVkl2VEZaTHVGUFZzWEw0QmYyc2hJcEcyaEN3MW1mZWQvMDkxbmpLY2JFNgphLzRYTGhqbFMrd0ovRmFqb1ppQnB2cWpVbGFNSWFhMXhXRlhqZGhFWHJycDdWeGUwd0FZMmtySFB4K21yQzdTCk5pQ3NXQ294VDhpRW1qRmpTR3R2VDVTVWhoKzRMVUM4QUpJcFZ1STFSZ2JDeEo2RTlRTFM5ckFCTjg2UjJFVysKUkM1ZlJOd0ZLbHAyWHEyMHJHRzJ3RmJRMVZCWlk5cENVUGlBLzJWT3lSSDdOQzltakR5blU2KzN3M0F3Rld1SQpsbXcwaVV1SUZOL2VnNGROeEQzbWt3R2dQL2xQQWdNQkFBR2pXVEJYTUE0R0ExVWREd0VCL3dRRUF3SUNwREFQCkJnTlZIUk1CQWY4RUJUQURBUUgvTUIwR0ExVWREZ1FXQkJUYmJJbWtQY2lkSFFJZWJ1ZlJDbW5YOC8vbnZEQVYKQmdOVkhSRUVEakFNZ2dwcmRXSmxjbTVsZEdWek1BMEdDU3FHU0liM0RRRUJDd1VBQTRJQkFRQ3Q5bXhtRGJZSgpkbEVoaXd1Z3ZLV3RsMEErbkhjMEpkakRyY21QcGlrTGVjTmNCV3cwUzVSNlo0am1hdGR6aEJ1ekZpam9OTnVrCkRDZkFVK0xXSGZ2QmozbFRYUURiZEdIdk1qUVAxRzllUnFyeVZpVExRc2RNYmZFSzRBRUF3N1A1U1RNOG1MNnQKaHVJT3RkdDh4cjRVR0VXODZWNWNma0w5QTFobmJuMkxGbWo2WUk1M2dUZFdkeGU3RDk4K3BrRXFSRjhmSUYwdQpXR2NzWmxJSG9ERnNyMjRvU1F6UU5SMUlETk51bko2YkJIdTFtQ04xTXcvbzRLenVvQU83dlFMQWYzQndPWTVWCkdvWFU2TTFacDM4Y3FjMFk5dHdQMVJsVmtacU5JbmRrenluYVZYMTZsUFRLazFZTnFxQlVpMFZWMnpLZU1wV0MKYXFwK1lGWE16K05YCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    server: https://192.168.99.240:6443
  name: kubernetes
contexts:
- context:
    cluster: ""
    user: ""
  name: default
- context:
    cluster: kubernetes
    namespace: default
    user: kubernetes-admin
  name: kubernetes-admin@kubernetes
- context:
    cluster: kubernetes
    namespace: swadhin-isolation-resource
    user: swadhin
  name: swadhin-context
- context:
    cluster: ""
    user: ""
  name: swadhin-isolation-resource
current-context: kubernetes-admin@kubernetes
kind: Config
preferences: {}
users:
- name: kubernetes-admin
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURJVENDQWdtZ0F3SUJBZ0lJSkZHSjJmbG55dFF3RFFZSktvWklodmNOQVFFTEJRQXdGVEVUTUJFR0ExVUUKQXhNS2EzVmlaWEp1WlhSbGN6QWVGdzB5TXpBNE1qWXhNek0zTXpKYUZ3MHlOREE0TWpVeE16UXlNelJhTURReApGekFWQmdOVkJBb1REbk41YzNSbGJUcHRZWE4wWlhKek1Sa3dGd1lEVlFRREV4QnJkV0psY201bGRHVnpMV0ZrCmJXbHVNSUlCSWpBTkJna3Foa2lHOXcwQkFRRUZBQU9DQVE4QU1JSUJDZ0tDQVFFQXZMUEhpTEc2K2VUUFZCQTMKWDNab1JGQ2xXbVRxOVljYVh4Qkc5N0RHTWpNSm1GVW5yUkp1ZmtkamFFK3U2RXIyN1grL3l0RnBrRlM2S3NKVApiYmpJaEx3MWRSZnFCMGZQY1AzNWpYaWtjUTZ4dDc1NHhSWEVjWXB5cTlDb2dva3diUURNS0MyaHU5Y1NERXJnCjI0bDFDSFBQVE4wWExNcnp6ZUxNRm1wMWNYa0ZvUWFrM1g5cms3VldKYWVLdG5wMFV4UENiZSsyU09uaXhPK3YKb05sR29TK29ydVVLaDJDYjRXL0FRRURpRUc5TzliNldLNytVdjFzUEJKcURPSkVTOG1FV1pHRm9mZU13ZmQrWApuYkY0eWx6UzVTZGxISGtwVzVsSmFrSFZOOWZ4Y2huL3VxRkdxcXNLdEZxQWJpUlNqRVoyVEd0dERTT0xaN29VCjlaWUY2UUlEQVFBQm8xWXdWREFPQmdOVkhROEJBZjhFQkFNQ0JhQXdFd1lEVlIwbEJBd3dDZ1lJS3dZQkJRVUgKQXdJd0RBWURWUjBUQVFIL0JBSXdBREFmQmdOVkhTTUVHREFXZ0JUYmJJbWtQY2lkSFFJZWJ1ZlJDbW5YOC8vbgp2REFOQmdrcWhraUc5dzBCQVFzRkFBT0NBUUVBaXJQcWxNQnRrT1doMXZ0NW8zeDRITnE0bnp2NnY2aWE0a0RyCkYvQmp5V21MckJMRHdVV0ZPRGM2em54T2o5T3R6eGZPQVREY2dBTmZ1aE15bGlwTC9ZS0cxcDhYSlcyS0NSbGcKdHBydzM3c2hMSmFnTG9OMG12V0NFS1ZNaVN5bktGL3kzV2ZqT1hkYnB4ajU0Z2ZoL0ZkWUI2UWpYL3VPemQ3TAp4VzQ3WWhveTYvRUZJeXYwV0F0K2pZRDlEVUxMR2xuTTJML29kVStOZS94YVJSaHRiMzFFYmFhbkRNYndXS21CCklXSHVmZm50N3I1cGxRVW9WdG1oWm83TTlvSTRrZS9haXgrZnBwSlhxYy9RVVFBcExBa3JUb1NlWnFhNEtyWkEKTXNFMitQV1R2Nm4zQzZmTXV5c1pzU3U3REJrOHd0RFhxQ1NCQjVaSVpveXRXVlV3U3c9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
    client-key-data: LS0tLS1CRUdJTiBSU0EgUFJJVkFURSBLRVktLS0tLQpNSUlFb2dJQkFBS0NBUUVBdkxQSGlMRzYrZVRQVkJBM1gzWm9SRkNsV21UcTlZY2FYeEJHOTdER01qTUptRlVuCnJSSnVma2RqYUUrdTZFcjI3WCsveXRGcGtGUzZLc0pUYmJqSWhMdzFkUmZxQjBmUGNQMzVqWGlrY1E2eHQ3NTQKeFJYRWNZcHlxOUNvZ29rd2JRRE1LQzJodTljU0RFcmcyNGwxQ0hQUFROMFhMTXJ6emVMTUZtcDFjWGtGb1FhawozWDlyazdWV0phZUt0bnAwVXhQQ2JlKzJTT25peE8rdm9ObEdvUytvcnVVS2gyQ2I0Vy9BUUVEaUVHOU85YjZXCks3K1V2MXNQQkpxRE9KRVM4bUVXWkdGb2ZlTXdmZCtYbmJGNHlselM1U2RsSEhrcFc1bEpha0hWTjlmeGNobi8KdXFGR3Fxc0t0RnFBYmlSU2pFWjJUR3R0RFNPTFo3b1U5WllGNlFJREFRQUJBb0lCQUdqL1Y3MVZ0NFlvckx4SApzYWZxaUtYS2dkZEVaQUJ1Umx3ekFHbjk4S29wLytMRkx5aDhJd01jMGRGTzFUSG4xSEhlTFdlN0VoUC9NUDl0CjFXSXQrVlR5TElTVTQrRmRNYTNiZzZvV1FObXZwVzlxQ21VUGNaa0R3ajZjQWNkd2NvT1VlQVM3TDAwSHBNRTIKUU51bkpubW5odWRyOWVNMG9tZ2pGQkE4K0ZCRVk2UXlpaSs3bnlvL29ZeVZXay8vNG5DMFhaRUI5ZWxUak96LwpQYVVjTVA4SFMyUTNmRWdQcU1NNFh6SzJaMTRFV3g5NWlQVnBTcWdaWE9IcW1JbmdRTXMrOTB5NFpJSHVkbnY3CmllbjFjU1g1Ri9xYTFOeHpIVEFDUCtFOXg0OHE2Z3lJMDVRZVVmZ2pvOWFzSXR3VFFFV1pIYkZOelFtUnc3K1UKU2h0azg2RUNnWUVBemdYNi9HVGh6MDJNRXdDc3dwdEtwSGthNjhlMVV2cjhxZEtpU3NZVUlkWXBSNFhlcnVUcAp4Q0xtb3dNdFRsN005Mm9DeFBmOGhBSW41S2xXcnZUYzNEK1FKL0wvN3hDRmJRS1U5aEtlYVh4VHVmOVVZSExEClRWRDFXVXhCSnhEYTFDWmcwcnRVQzg4bU9YMExOMVR4UXltVnhWay9SWjFKcnFNZmc0SnVtV1VDZ1lFQTZub3AKVmtNakIrR1ZhdUNqWnNnNzk4ZEhTM1RaM2dKV0pTamN5T3NvRHVHZ3g1cGVFTGZEbUtQa2tpajVLbzVMMUtJMQpOVWFzT0pjWUNFa0xTUE9ZOU5hUW03REdramh0Um9FVGQzdEU5MFdLRXNyUm1wZVpMV21MUGRXMTdGUzNHWjc5CncwQjIyR051OFQxODJhVEdhWmJ3YVhCVk5Melg1c2lRSERiTTlEVUNnWUJBRTQ0WE44MGZhNC80VFFwdVVGd3IKd1ZyRklFemQ3Ui91Tll1eVU5N3BFekd0aEE1Wk9Pc1h6SDhORGl6bUpnZjduMllUR3NuWHlNL2RoMmxsYXRUUwpUNWFuUmlXaGxmTFpqNmNDelpHbFh6eXZLYUYxaWR3Q1RQNng4a3lGT1BIR2I5VkhWV256Yms4R0xFVHp4YUJ2Cjhod1owQU1reEtHcEJpVUVBdW9oSFFLQmdGaXZvL3J3b2N0VlU0SjlQTkNmWTY4d1BKTVp1MTN4WEV2cHpMaGgKMldEbmpqeHc4cXM0Rms4aGprNktHTlF6eGhMQzE0VXpHZWk5bldWazIxUFliejRMK2Q0cFdySHJqY2xoQU0vcwpYQVY2MCtLUHUvL1EzeXNDQkp4NnZMaUt3a1o2a0ZqTmhTWUxWZWNBN3J3VFNzaWRRb2xlNTV0dTRlcDBhYTJDClBMc1JBb0dBYTdPMFpIbGVTSzZGNGgrTk14YWdEUFhUMzIzUXJ5V1BPNVpWMElMeldmYVMwaFhWS3VDYkluUEYKUEdVcklYcEFvOUI3UXFZdENtSEZ6NGhXNUV1aXgyZStPNmpVWWZnZlh6blFkQlpKakpwYUhMZE5mektSUmpvVApzdTF1MTdSMzB3ckUrUVNDMElhTnFRc01ZVjRVZW9lWTlIdyt2TVoxbzF4Q29MbWlKa0E9Ci0tLS0tRU5EIFJTQSBQUklWQVRFIEtFWS0tLS0tCg==
- name: swadhin
  user:
    token: eyJhbGciOiJSUzI1NiIsImtpZCI6IjU5Yjl1NEZoNVhScTVGYXhrMDcwRk16N1lYcFFhZ1JLSERrSmlwRDA2R2sifQ.eyJhdWQiOlsiaHR0cHM6Ly9rdWJlcm5ldGVzLmRlZmF1bHQuc3ZjLmNsdXN0ZXIubG9jYWwiXSwiZXhwIjoxNzAyODI3NTc2LCJpYXQiOjE3MDI4MjM5NzYsImlzcyI6Imh0dHBzOi8va3ViZXJuZXRlcy5kZWZhdWx0LnN2Yy5jbHVzdGVyLmxvY2FsIiwia3ViZXJuZXRlcy5pbyI6eyJuYW1lc3BhY2UiOiJzd2FkaGluLWlzb2xhdGlvbi1yZXNvdXJjZSIsInNlcnZpY2VhY2NvdW50Ijp7Im5hbWUiOiJzd2FkaGluIiwidWlkIjoiZWU3MTRhYzctOWE4YS00NWMwLWFmNDEtY2MzMDhhMTAzNzViIn19LCJuYmYiOjE3MDI4MjM5NzYsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDpzd2FkaGluLWlzb2xhdGlvbi1yZXNvdXJjZTpzd2FkaGluIn0.ciR3HGrgCkO6QvCrv44fNGoZ_TJJFycRuZ7q1RAWqDxiwLE_q0_pP1hcXXNnBRlCPDWEpylz58oIWFSX1WEOZ2n92-wtVYA6GSA9TYDmbwIQFGaS2B2Wgw9Q7FOcmFXXRCXJJUKqOcdXRMirjm-3VCtvxRqPxhxFg8fyHbrn10jmfughG2sI8X_4bCwECGlbVkZXV4vmzeB4J8Bt18y7IQ8Nah5vFHHF6-wtj6eLmKZ_8EVxMeH_mvGy8AZpmhsFJ593h_CFgRXyJnZO37_GP5iaS9F8llx5qJ1kum-f96UHbROxh5grwriUWnK6i0Wc6aWd1B_j5ttl1JUhBokI6w
~~~

checked the api endpoints which is working fine and no error founds in containers.
~~~~
[root@k8-rook-ceph-1 .kube]# curl -ILk https://192.168.99.240:6443
HTTP/2 403
audit-id: 94508b2d-19c6-4860-8de5-a19b908c52ad
cache-control: no-cache, private
content-type: application/json
x-content-type-options: nosniff
x-kubernetes-pf-flowschema-uid: 5fd950d7-f176-4f9b-a01a-07b4e65141d4
x-kubernetes-pf-prioritylevel-uid: 0881cd77-c6b8-451b-b1f9-4f70ebc17b88
content-length: 218
date: Tue, 03 Sep 2024 06:08:36 GMT
~~~~


check with the container status, which are running fine
~~~~
[root@k8-rook-ceph-1 ~]#  crictl  --runtime-endpoint unix:///var/run/cri-dockerd.sock ps
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD
e6bc987fc076f       b462ce0c8b1ff       8 days ago          Running             kube-scheduler            30                  67bccf47b1c9d       kube-scheduler-k8-rook-ceph-1
7ac57d67a9888       821b3dfea27be       8 days ago          Running             kube-controller-manager   31                  262bc4e3968a9       kube-controller-manager-k8-rook-ceph-1
1c54b18fa005c       ead0a4a53df89       10 days ago         Running             coredns                   0                   4dcfef6c7236a       coredns-8ff65d846-v7s26
f54fb187fb1d4       5e785d005ccc1       10 days ago         Running             calico-kube-controllers   0                   72ce7d9247430       calico-kube-controllers-6b87fdccff-6jlpx
c4c91fca8674a       08616d26b8e74       8 weeks ago         Running             calico-node               1                   53e4537151588       calico-node-rp4fr
0dc21163ab9c9       6cdbabde3874e       8 weeks ago         Running             kube-proxy                2                   35fdfdfa28e70       kube-proxy-zdfrs
2752b2d5de0bd       5c801295c21d0       8 weeks ago         Running             kube-apiserver            6                   2784e8a07abc1       kube-apiserver-k8-rook-ceph-1
3a0a636c3120e       73deb9a3f7025       8 weeks ago         Running             etcd                      6                   c3bb78916d465       etcd-k8-rook-ceph-1
~~~~
kubelet log details
~~~
[root@k8-rook-ceph-1 ~]# journalctl -u kubelet
-- Logs begin at Sat 2024-08-31 07:46:09 UTC, end at Tue 2024-09-03 06:09:42 UTC. --
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: I0831 07:46:10.420102     945 log.go:194] http: TLS handshake error from 192.168.99.172:53119: remote error: tls: bad certificate
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.508513     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.508573     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.510358     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.510422     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.514729     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.514787     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.517627     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.517703     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.519343     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:10 k8-rook-ceph-1 kubelet[945]: E0831 07:46:10.519392     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:12 k8-rook-ceph-1 kubelet[945]: I0831 07:46:12.920954     945 log.go:194] http: TLS handshake error from 192.168.99.172:55251: remote error: tls: bad certificate
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.524159     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.524445     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.529815     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.529892     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.534220     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.534279     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.536999     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.537057     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.538638     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:20 k8-rook-ceph-1 kubelet[945]: E0831 07:46:20.538717     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:25 k8-rook-ceph-1 kubelet[945]: I0831 07:46:25.409643     945 log.go:194] http: TLS handshake error from 192.168.99.172:28793: remote error: tls: bad certificate
Aug 31 07:46:27 k8-rook-ceph-1 kubelet[945]: I0831 07:46:27.914482     945 log.go:194] http: TLS handshake error from 192.168.99.172:1607: remote error: tls: bad certificate
Aug 31 07:46:30 k8-rook-ceph-1 kubelet[945]: E0831 07:46:30.544019     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:30 k8-rook-ceph-1 kubelet[945]: E0831 07:46:30.544093     945 container_log_manager.go:268] "Failed to rotate log for container" err="failed to rotate log \"/var/log/pods/>
Aug 31 07:46:30 k8-rook-ceph-1 kubelet[945]: E0831 07:46:30.545914     945 remote_runtime.go:753] "ReopenContainerLog from runtime service failed" err="rpc error: code = Unknown desc =>
Aug 31 07:46:30 k8-rook-ceph-1 kubelet[945]: E0831 07:46:30.545977     945 container_log_manager.go:268] "Failed to rotate log for container" err="faile
~~~


## root causes:
Actually, certificates are expired . find the below the reference.
~~~~
[root@k8-rook-ceph-1 ~]# kubeadm certs check-expiration
[check-expiration] Reading configuration from the cluster...
[check-expiration] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[check-expiration] Error reading configuration from the Cluster. Falling back to default configuration

CERTIFICATE                EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf                 Aug 25, 2024 13:42 UTC   <invalid>       ca                      no
apiserver                  Aug 25, 2024 13:42 UTC   <invalid>       ca                      no
apiserver-etcd-client      Aug 25, 2024 13:42 UTC   <invalid>       etcd-ca                 no
apiserver-kubelet-client   Aug 25, 2024 13:42 UTC   <invalid>       ca                      no
controller-manager.conf    Aug 25, 2024 13:42 UTC   <invalid>       ca                      no
etcd-healthcheck-client    Aug 25, 2024 13:42 UTC   <invalid>       etcd-ca                 no
etcd-peer                  Aug 25, 2024 13:42 UTC   <invalid>       etcd-ca                 no
etcd-server                Aug 25, 2024 13:42 UTC   <invalid>       etcd-ca                 no
front-proxy-client         Aug 25, 2024 13:42 UTC   <invalid>       front-proxy-ca          no
scheduler.conf             Aug 25, 2024 13:42 UTC   <invalid>       ca                      no

CERTIFICATE AUTHORITY   EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
ca                      Aug 23, 2033 13:42 UTC   8y              no
etcd-ca                 Aug 23, 2033 13:42 UTC   8y              no
front-proxy-ca          Aug 23, 2033 13:42 UTC   8y              no
~~~~

### How I resolved it:
1. renew the certifcate using `kuebadm`
~~~
[root@k8-rook-ceph-1 ~]# kubeadm certs renew all
[renew] Reading configuration from the cluster...
[renew] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
[renew] Error reading configuration from the Cluster. Falling back to default configuration

certificate embedded in the kubeconfig file for the admin to use and for kubeadm itself renewed
certificate for serving the Kubernetes API renewed
certificate the apiserver uses to access etcd renewed
certificate for the API server to connect to kubelet renewed
certificate embedded in the kubeconfig file for the controller manager to use renewed
certificate for liveness probes to healthcheck etcd renewed
certificate for etcd nodes to communicate with each other renewed
certificate for serving etcd renewed
certificate for the front proxy client renewed
certificate embedded in the kubeconfig file for the scheduler manager to use renewed

Done renewing certificates. You must restart the kube-apiserver, kube-controller-manager, kube-scheduler and etcd, so that they can use the new certificates.
~~~

then copy the kubernetes config file to your local home directory
~~~
[root@k8-rook-ceph-1 ~]# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
cp: overwrite '/root/.kube/config'? y
[root@k8-rook-ceph-1 ~]# sudo chown $(id -u):$(id -g) $HOME/.kube/config
~~~

finally, I can able to the kubernetes objects using `kubectl`
~~~
[root@k8-rook-ceph-1 ~]# kubectl -n kube-system get cm kubeadm-config -o yaml
apiVersion: v1
data:
  ClusterConfiguration: |
    apiServer:
      extraArgs:
        authorization-mode: Node,RBAC
      timeoutForControlPlane: 4m0s
    apiVersion: kubeadm.k8s.io/v1beta3
    certificatesDir: /etc/kubernetes/pki
    clusterName: kubernetes
    controllerManager: {}
    dns: {}
    etcd:
      local:
        dataDir: /var/lib/etcd
    imageRepository: registry.k8s.io
    kind: ClusterConfiguration
    kubernetesVersion: v1.28.1
    networking:
      dnsDomain: cluster.local
      serviceSubnet: 10.96.0.0/12
    scheduler: {}
kind: ConfigMap
metadata:
  creationTimestamp: "2023-08-27T11:28:12Z"
  name: kubeadm-config
  namespace: kube-system
  resourceVersion: "234"
  uid: 8d6cd618-8156-4d10-8ac6-9c76275475ef
~~~

after Done renewing certificates. You must restart the kube-apiserver, kube-controller-manager, kube-scheduler and etcd, so that they can use the new certificates.
