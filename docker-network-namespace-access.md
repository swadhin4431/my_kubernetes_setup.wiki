1. Identify the container PID 
~~~
root@ceph:/var/run/netns# docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED       STATUS       PORTS                                   NAMES
27d3886d3cea   nginx     "/docker-entrypoint.…"   4 hours ago   Up 4 hours   0.0.0.0:8080->80/tcp, :::8080->80/tcp   frosty_boyd
~~~
~~~
root@ceph:~# docker inspect 27d3886d3cea | grep -i pid
            "Pid": 2427,
            "PidMode": "",
            "PidsLimit": null,
~~~

2. then, go the process directory.
~~~
root@ceph:~# cd /proc/2427/ns/
root@ceph:/proc/2427/ns# ls
cgroup  ipc  mnt  net  pid  pid_for_children  user  uts
~~~

3. create a symlink link between the ns and container id
~~~
root@ceph:~# ln -sfT /proc/2427/ns/net /var/run/netns/$container_id
root@ceph:/var/run/netns# ls
27d3886d3cea
~~~

4. now, check the ns using containerid
~~~~
root@ceph:/var/run/netns# ip netns list
27d3886d3cea (id: 0)
~~~~
~~~~
root@ceph:/var/run/netns# ip netns exec 27d3886d3cea ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
12: eth0@if13: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:ac:11:00:02 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 172.17.0.2/16 brd 172.17.255.255 scope global eth0
       valid_lft forever preferred_lft forever
~~~~

