# Table of Contents

* [Preface](#preface)
  * [Firewall Setup](#firewall-Setup)
* [Installation](#installation)
  * [Source deployment](#source-deployment)
  * [Docker deployment](#docker-deployment)
* [Configuration](#configuration)
  * [Folder layout](#folders)
  * [Create certificate](#setup-certificate)
  * [Create meta information](#setup-meta-information)
  * [Create resources](#setup-resources)

# Preface

There are multiple ways to install FITeagle 2:
 * Native installation with maven for **development**
 * Docker based deployment for **production**

## Firewall Setup

Allow incoming TCP connections to port ```8443``` (SSL). In particular disallow access to TCP port ```9990```.

# Installation

## Source deployment

Installing, running and testing FITeagle 2 is as easy as executing:

    curl -fsSkL fiteagle.org/bootstrap | bash -s init deployFT2 deployFT2sfa testFT2sfa

This should look like this:

![](img/fiteagle_install_command.png)

After about 3 to 10 minutes everything has been downloaded, extracted, configured at tested. As a result, the SFA tests should all be green and pop up on your screen:

![](img/fiteagle_install_sfa_check.png)

## Docker deployment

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

# Configuration

## Folders

The following directories should have been created:

 * **adapters**: The southbound resource adaption layer.
 * **api**: A lightweight shared API specification for each FITeagle module.
 * **bootstrap**: Everything needed to get everything up and running as quick as possible. E.g., the script you executed above.
 * **core**: The core modules used in FITeagle. E.g., user management, reservations, configuration, authentication, ...
 * **native**: Everything native to FITeagle that does not relate to other standards.
 * **server**: The running WildFly installation, log files, etc.
 * **sfa**: The SFA northbound delivery mechanism.
 * **tmp**: Downloaded binaries and configuration files. Acts also as a cache for the next setup.

## Setup certificate

In order to officially join a federation, some security measures have to be conducted.

### Own certificate

A proper certificate has to be created first. For this:

1. Edit the file ```bootstrap/bin/createNewServerCert.cfg``` 
2. Edit the file ```bootstrap/bin/createNewServerCert.sh``` 
3. Execute ```bootstrap/bin/createNewServerCert.sh``` using the password ```jetty6```
4. Execute ```cp ssl.keystore server/wildfly/standalone/configuration/jetty-ssl.keystore```) 
5. Restart FITeagle: ```./bootstrap/fiteagle.sh restartJ2EE```.
6. Test it by opening [https://localhost:8443](https://localhost:8443) and look at the certificate.

### Trusted CAs

In order to configure which CAs are trusted wrt to user certificates, please have a look at the current list of CAs:

```keytool -keystore server/wildfly/standalone/configuration/jetty-ssl.truststore --storepass jetty6 -list```

## Setup meta information

To setup information about the testbed, edit the file ```.fiteagle/fiteagle.properties``` and change the name spaces to the one that applies to your setup.

Now update your Testbed-Ontology and your needed Config-Files with the given methods [here](https://github.com/FITeagle/api/blob/master/README.md)

In order to get a properly working adapter/testbed/service/sfa please read the respective README of each component you want to deploy:
[SFA](https://github.com/FITeagle/sfa) | [Adapter](https://github.com/FITeagle/adapters) | 
[Testbed-Ontology](https://github.com/FITeagle/core)

## Setup resources

A detailed guide on how to integrate new resources / services is shown on [on this wiki page](../How-to-write-an-adapter).
