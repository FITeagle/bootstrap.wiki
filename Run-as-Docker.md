FITeagle can be perfectly run inside a Docker container

currently there is no pre-build version available in the docker hub however we provide a `Dockerfile` to easily build your own Docker image. 
The `Dockerfile` uses the bootstrap script to install the dependencies and the latest FITeagle binaries from our snapshot repository. 

The script `docker_watcher.sh` is used by our demo installation (demo.fiteagle.org) to periodically rebuild and restart the Docker instance when there are new commits in the repository that pass travis-ci build.