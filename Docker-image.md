## Menu
- [Releases](#releases)
- [Managing containers](#managing-containers)
- [Change password](#change-password)
- [Tips](#tips)

=====

### [Releases](#releases)
The Gaggle Docker images are built automatically. They are two branches : 
- Master
- Dev

Actual releases that you can pull : 
- 0.1.0

##### To pull the latest image : 
```
docker pull j8la/gaggle:latest
```
or
```
docker pull j8la/gaggle
```

##### To pull a specific release : 
```
docker pull j8la/gaggle:release-0.1.0
``` 

##### To pull a dev image (not recommanded cause no release management on this) : 
```
docker pull j8la/gaggle:dev
```

=====

### [Managing containers](#managing-containers)

To start Gaggle in Docker container :
```
docker run -d --net=host jbla/gaggle myid
```

"myid" is the cluster id that will be used for discovery. If it's not specified, the cluster id "gaggle" will be used :
```
docker run -d --net=host jbla/gaggle
```

Multicast and Docker are problematic for now, so only one Gaggle instance must be used by host with the **--net=host** option. This can evolve in the future with next Docker releases (i really hope). 

=====

### [Change password](#change-password)
To change password, your container must be running : 
```
docker exec -it [name] ./gpass
docker stop [name]
docker start [name]
```

=====

### [Tips](#tips)
If you use Swarm clusters and want to identify the container by name in a better way :
```
docker run -d --name gaggle-$(hostname) --net=host jbla/gaggle myid
 
CONTAINER ID     IMAGE          COMMAND                  CREATED          STATUS          PORTS    NAMES
ec35a2fc22ee     jbla/gaggle    "node gaggle.js -c my"   7 seconds ago    Up 6 seconds             gaggle-my-hostname1
```
