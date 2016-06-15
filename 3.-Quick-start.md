## Menu
- [NodeJS](#nodejs)
- [Docker](#docker)

=====

### [NodeJS](#nodejs)
To start Gaggle, nothing is more simple. For each deployed instance :
```
node gaggle-js -c [id]
```
Where "id" is the cluster id that will be used for discovery.

To change the default login and password, you can execute the ./gpass script and then restart Gaggle.

=====

### [Docker](#docker)
To start Gaggle in Docker container :
```
docker run --net=host -d jbla/gaggle myid
```

"myid" is the cluster id that will be used for discovery. If it's not specified, the cluster id "gaggle" will be used :
```
docker run -d --net=host jbla/gaggle
```

Multicast and Docker are problematic for now, so only one Gaggle instance must be used by host with the **--net=host** option. This can evolve in the future with next Docker releases (i really hope). 

To change password, your container must be running : 
```
docker exec -it [name] ./gpass
docker stop [name]
docker start [name]
```

More informations on Docker image in the [dedicated section](https://github.com/j8la/gaggle/wiki/docker-image)