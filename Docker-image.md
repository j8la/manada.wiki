## Menu
- [Releases](#releases)
- [Managing containers](#managing-containers)
   - [Start container](#start-container)
   - [Change password](#change-password)
   - [Memory](#memory)
- [Tips](#tips)

=====

### [Releases](#releases)
The Gaggle Docker images are built automatically. They are two branches : 
- Master
- Dev

Actual releases that you can pull : 
- 0.5.1
- 0.1.0

##### To pull the latest image : 
```
docker pull j8la/gaggle:latest
```
or
```
docker pull jbla/gaggle
```

##### To pull a specific release : 
```
docker pull jbla/gaggle:release-0.5.1
``` 

##### To pull a dev image (not recommanded cause no release management on this) : 
```
docker pull jbla/gaggle:dev
```

=====

### [Managing containers](#managing-containers)

#### [Start container](#start-container)
To start Gaggle in Docker container :
```
docker run -d --net=host jbla/gaggle myid
```

"myid" is the cluster id that will be used for discovery. If it's not specified, the cluster id "gaggle" will be used :
```
docker run -d --net=host jbla/gaggle
```

Multicast and Docker are problematic for now, so only one Gaggle instance must be used by host with the **--net=host** option. This can evolve in the future with next Docker releases (i really hope). 


#### [Change password](#change-password)
To change password, your container must be running : 
```
docker exec -it [name] ./gpass
docker stop [name]
docker start [name]
```

#### [Memory](#memory)
It is advisable to define the memory limit of the container in order to control resources consumption. Basically, an empty Gaggle's store consumes about 44 Mo for NodeJS engine and the modules. The store lives in memory without compression, so you have to define the limits according to your own estimation of the consumption.

For example, to limit consumption at 60 Mo (About 16 MB usable for the store) : 
```
docker run -d -m 60M --net=host jbla/gaggle
```

If you come across the following error : 
```
WARNING: Your kernel does not support memory limit capabilities. Limitation discarded.
```

You have to edit *"/etc/default/grub"* and put the following line at the end of the file : 
```
GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"
```

Then : 
```
update-grub
```

This should work after a reboot.

=====

### [Tips](#tips)
If you use Swarm clusters and want to identify the container by name in a better way :
```
docker run -d --name gaggle-$(hostname) --net=host jbla/gaggle myid
 
CONTAINER ID     IMAGE          COMMAND                  CREATED          STATUS          PORTS    NAMES
ec35a2fc22ee     jbla/gaggle    "node gaggle.js -c my"   7 seconds ago    Up 6 seconds             gaggle-my-hostname1
```
