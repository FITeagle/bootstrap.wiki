There are multiple ways to install FITeagle 2:
 * native installation with maven for **development**
 * Docker based deployment for **production**

# Docker deployment
**Note**: for the docker deployment a x64 based linux system is needed.
## Preperation
 * install docker. for ubuntu type ```apt-get install docker-io```
 * Allow a single incoming TCP connection that will be forwared to the running fiteagle docker image. 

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
We provide a script to setup, deploy and maintain a Docker installation of FITeagle. 
Start the process by running 
```
curl -fsSL https://github.com/FITeagle/bootstrap/raw/master/bin/docker_watcher.sh | bash -s -- -f
```

# Native installation
## Firewall Setup

Allow incoming TCP connections to port ```8443``` (SSL). In particular disallow access to TCP port ```9990```.

## Bootstrap

Installing, running and testing FITeagle 2 is as easy as executing:

    curl -fsSL fiteagle.org/bootstrap | bash -s init deployFT2 deployFT2sfa testFT2sfa

After about 3 to 10 minutes everything should work.

## Setup certificate

In order to officially join a federation, a proper certificate has to be created. For this edit the files ```bootstrap/bin/createNewServerCert.cfg``` and ```bootstrap/bin/createNewServerCert.sh``` and execute the later using the password ```jetty6```. 
Then, copy one file (```cp ssl.keystore server/wildfly/standalone/configuration/jetty-ssl.keystore```) and restart FITeagle (```./bootstrap/fiteagle.sh restartJ2EE```).
Now the FITeagle should use the new certificate. Test it by opening [https://localhost:8443](https://localhost:8443) and look at the certificate.

## Setup meta information

First, edit the file ```.fiteagle/fiteagle.properties``` and change the name spaces to the one that applies to your setup.

Now update your Testbed-Ontology and your needed Config-Files with the given methods [here](https://github.com/FITeagle/api/blob/master/README.md)

In order to get a properly working adapter/testbed/service/sfa please read the respective README of each component you want to deploy:
[SFA](https://github.com/FITeagle/sfa) | [Adapter](https://github.com/FITeagle/adapters) | 
[Testbed-Ontology](https://github.com/FITeagle/core)
## Setup resources