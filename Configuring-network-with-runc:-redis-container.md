
As of today, network configuration doesn't seem trivial with *runc*, or to say its not well integrated with *runc*. It has a hook system that will support you in adding networking to your containers. And as posted in [#201(comment)](https://github.com/opencontainers/runc/issues/201#issuecomment-182626457) it seems to be the way to go.

So lets  try to use it and configure our redis app container from docker-hub and run it with docker-runc.

##Prepare your image
```
$ mkdir -p /home/runc/redis/rootfs
$ cd /home/runc/redis
$ docker export $(docker create redis) | tar -C rootfs -xvf -
$ docker-runc spec
```

## Install netns
We will use *netns* utility from [link](https://github.com/jfrazelle/netns) to manage bridge networking for our containers. 
Follow these steps to install netns

1. Install go1.6
```
$ curl -O https://storage.googleapis.com/golang/go1.6.linux-amd64.tar.gz
$ tar -xvf go1.6.linux-amd64.tar.gz
$ mv go /usr/local
```

2. Configure GOROOT and GOPATH
```
$ vi ~/.profile

export PATH=$PATH:/usr/local/go/bin
export GOROOT=/usr/local/go
export GOPATH=/usr/local/go

```
3. get netns and dependent packages
```
go get github.com/Sirupsen/logrus
go get github.com/boltdb/bolt
go get github.com/docker/libnetwork/iptables
go get github.com/jfrazelle/netns/ipallocator
go get github.com/opencontainers/runc/libcontainer/configs
go get github.com/vishvananda/netlink
go get github.com/vishvananda/netns
```

4. Install netns package
```
$ cd /usr/local/go/src/github.com/jfrazelle/netns/
$ make
$ make install
```

## Configure your redis app
We need to make following changes to config.json manually (atleast for now) to make redis server accessible over (bridge) network from host.

1. Disable terminal 
```
...
"process": {
                "terminal": false,
...
```
2. Add redis-server entrypoint
```
...
"args": [
                        "redis-server"
                ],
...
```
Make sure '/usr/local/bin/' is in the 'evv' PATH.

3. Disable readonly flag for rootfs
```
...
"root": {
                "path": "rootfs",
                "readonly": false
        },
...
```
4. Configure netns in hook
```
...
"hooks": {
                "prestart": [
                {
                        "path": "/usr/local/go/bin/netns"
                }
                ]
        },
...
```

## Start redis app container
```
$ docker-runc run -d eureka
....
1:M 22 Sep 19:20:25.684 # Server started, Redis version 3.2.3
1:M 22 Sep 19:20:25.684 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
1:M 22 Sep 19:20:25.684 * DB loaded from disk: 0.000 seconds
1:M 22 Sep 19:20:25.684 * The server is now ready to accept connections on port 6379
```

## Access your redis 
Make sure container is running
```
$ cd /home/runc/redis
$ docker-runc list
ID          PID         STATUS      BUNDLE             CREATED
eureka      3784        running     /home/runc/redis   2016-09-22T19:21:04.582325631Z
```

You can check the ip address allocated by netns to your application.
```
$ netns list
IP                  LOCAL VETH          PID                 STATUS              NS FD
172.19.0.8          netnsv0-3784        3784                running             4
```

You can access redis server from host by connecting on this IP.
```
$ redis-cli -h 172.19.0.8
172.19.0.8:6379>ping
PONG
172.19.0.8:6379> APPEND mykv "Hello world"
(integer) 11
172.19.0.8:6379> get mykv
"Hello world"
```

## Checkpoint/Restore redis container
Currently, I am having problem restoring the checkpointed redis container. If you want to give it a try, follow these instructions

1. Change docker-run command 
```
$ cd /home/runc/redis
$ docker-runc --criu /usr/local/sbin/criu run eureka
```

If I start container in detached mode, ```run -d..``` i get error in checkpointing. So I start it without it.

2. Checkpoint you container
```
$ docker-runc checkpoint --image-path /home/checkpoint/redis/img --work-path /home/checkpoint/redis/wdir --tcp-established  eureka
```

3. Check that it will stop your container ```docker-run list```, it will destroy the network ```netns list```

4. Restore contaianer
```
$ docker-runc restore --image-path /home/checkpoint/redis/img --work-path /home/checkpoint/redis/wdir --tcp-established eureka
criu failed: type NOTIFY errno 0
log file: /home/checkpoint/redis/wdir/restore.log
```

5. Check log
```
$ tail -f /home/checkpoint/redis/wdir/restore.log
(00.219362)      1: Restoring link lo type 1
(00.220594)      1: Restoring link eth0 type 2
(00.220606)      1: Restoring netdev eth0 idx 77
(00.220616)      1: Restore ll addr (62:../6) for device
(00.244838)      1: Warn  (libnetlink.c:54): ERROR -17 reported by netlink
(00.244854)      1: Error (net.c:1014): Can't restore link
(00.276850) Error (cr-restore.c:994): 5191 killed by signal 9: Killed
(00.304856) Error (cr-restore.c:1857): Restoring FAILED.
```