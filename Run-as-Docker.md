#Maintaining a Docker based FITeagle instance

## Docker image creation and execution
currently there is no pre-build version available in the docker hub however a `Dockerfile` is provided to easily build your own Docker image. 
The `Dockerfile` uses the bootstrap script to install the dependencies and the latest FITeagle binaries from our snapshot repository. 

```shell
git clone https://github.com/FITeagle/bootstrap.git fiteagle-bootstrap
cd fiteagle-bootstrap/docker
docker build --no-cache --tag=fiteagle2bin .
docker run -d --name=ft2 -p 8443:8443
```
now the FITeagle2 service is reachable via [https://localhost:8443/](https://localhost:8443/)

## helper script


##OLD
FITeagle can be perfectly run inside a Docker container

currently there is no pre-build version available in the docker hub however we provide a `Dockerfile` to easily build your own Docker image. 
The `Dockerfile` uses the bootstrap script to install the dependencies and the latest FITeagle binaries from our snapshot repository. 

The script `docker_watcher.sh` is used by our demo installation (demo.fiteagle.org) to periodically rebuild and restart the Docker instance when there are new commits in the repository that pass travis-ci build.