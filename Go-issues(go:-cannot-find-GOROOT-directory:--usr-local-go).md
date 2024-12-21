## issues:
go: cannot find GOROOT directory: /usr/local/go
~~~
[root@master-k8-node-01 bin]# go version
go: cannot find GOROOT directory: /usr/local/go
~~~

## Root Cause:
1.  unable to execute the go command due to bash profile permission issue.


## solution:

1. directory sturcture
~~~
[root@master-k8-node-01 go]# ls
api  bin  codereview.cfg  CONTRIBUTING.md  doc  go.env  lib  LICENSE  misc  PATENTS  pkg  README.md  SECURITY.md  src  test  VERSION
[root@master-k8-node-01 go]# pwd
/root/go
~~~

2. create directory  to mitigate the go bash permission issue.
~~~
[root@master-k8-node-01 go]# mkdir /usr/local/go/
[root@master-k8-node-01 go]# mkdir /usr/local/go/bin/
~~~

3. copy go bin directory
~~~
[root@master-k8-node-01 go]# ls
api  bin  codereview.cfg  CONTRIBUTING.md  doc  go.env  lib  LICENSE  misc  PATENTS  pkg  README.md  SECURITY.md  src  test  VERSION
[root@master-k8-node-01 go]# pwd
/root/go
~~~
~~~
[root@master-k8-node-01 go]# cp -r bin/ /usr/local/go/bin/
~~~

4. export the local bin to the bash profile
~~~
[root@master-k8-node-01 bin]# export PATH=$PATH:/usr/local/go/bin
~~~

5. now, check the go version
~~~
[root@master-k8-node-01 go]# go version
go version go1.23.4 linux/amd64
~~~