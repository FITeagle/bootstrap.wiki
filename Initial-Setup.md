# Table of Contents

* [Preface](#preface)
  * [Firewall Setup](#firewall-setup)
  * [Software Setup](#software-setup)
* [Installation](#installation)
  * [Native deployment](#native-deployment)
  * [Docker deployment](#docker-deployment)
* [Further Testing](#further-testing)
* [New Adapter](#new-adapter)
* [Configuration](#configuration)
  * [Folder layout](#folders)
  * [Create certificate](#setup-certificate)
  * [Create meta information](#setup-meta-information)
  * [Create resources](#setup-resources)

# Preface

There are multiple ways to install FITeagle 2:
 * Native installation with maven for **development**
 * Native installation with binaries for **production**
 * Docker based deployment for **production**

## Firewall Setup

Allow incoming TCP connections to port ```8443``` (SSL). In particular disallow access to TCP port ```9990```.

## Software Setup

Depending on the type of system and type of installation, some software packages have to be installed. Here is an example for Ubuntu 14.04 for a binary installation:

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-add-repository ppa:andrei-pozolotin/maven3
    sudo apt-get update
    sudo apt-get install oracle-java8-installer maven3 unzip
    sudo adduser fiteagle 
    su fiteagle
    cd

# Installation

## Native Deployment

Installing, running and testing FITeagle 2 is as easy as executing:

    # Source based
    curl -fsSkL fiteagle.org/bootstrap | bash -s init deployFT2 deployFT2sfa testFT2sfa
    # Binary based
    bash <(curl -fsSkL fiteagle.org/sfa)

This should look like this:

![](img/fiteagle_install_command.png)

After about 3 to 10 minutes everything has been downloaded, extracted, configured at tested. As a result, the SFA tests should all be green and pop up on your screen:

![](img/fiteagle_install_sfa_check.png)

It's probably a good idea to make the start of FITeagle permanent on this system. An example for Ubuntu 14.04:

    sudo ln -s /home/fiteagle/bootstrap/bin/fiteagled /etc/init.d/fiteagled
    sudo update-rc.d fiteagled defaults

## Quick-Start Docker deployment

**Note**: for the docker deployment a x64 based linux system is needed.
## Preperation
 * install docker. for ubuntu type ```apt-get install docker-io```
 * Allow a single incoming TCP connection that will be forwared to the running fiteagle docker image. 

We provide a script to setup, deploy and maintain a Docker installation of FITeagle. 
Start the process by running 
```
curl -fsSL https://github.com/FITeagle/bootstrap/raw/master/bin/docker_watcher.sh | bash -s -- -f
```
now the FITeagle2 service is reachable via [https://localhost:8443/](https://localhost:8443/)

Please refer to the more detailed [instructions](Run-as-Docker) how to configure thr Docker based FITeagle instance.

# Further Testing

After FITeagle has been downloaded, configured and tested, you can further test the installation using SFA specific user tools:

1. Execute ```./bootstrap/fiteagle.sh runJfed``` or download the client from http://jfed.iminds.be
2. Login using the certificate located at ```integration-test/conf/cli.pem``` and use the password ```testing1```
3. Click on "New" > "RSpec Editor"
4. Paste the following RSpec
```
<rspec type="request" xmlns="http://www.geni.net/resources/rspec/3"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.geni.net/resources/rspec/3 http://www.geni.net/resources/rspec/3/request.xsd ">
    <node client_id="motor-2"
        component_id="urn:publicid:IDN+localhost+node+http%3A%2F%2Flocalhost%2Fresource%2FMotorGarage-1"
        component_manager_id="urn:publicid:IDN+localhost+authority+cm" component_name="MotorGarage-1">
        <sliver_type name="http://open-multinet.info/ontology/resource/motor#Motor"/>
        <location x="410.0"
            xmlns="http://jfed.iminds.be/rspec/ext/jfed/1" y="185.0"/>
        <interface client_id="motor-1:if0">
            <ip address="192.168.0.2" netmask="255.255.255.0" type="ipv4"/>
        </interface>
    </node>
    <node client_id="motor-1"
        component_id="urn:publicid:IDN+localhost+node+http%3A%2F%2Flocalhost%2Fresource%2FMotorGarage-1"
        component_manager_id="urn:publicid:IDN+localhost+authority+cm" component_name="MotorGarage-1">
        <sliver_type name="http://open-multinet.info/ontology/resource/motor#Motor"/>
        <location x="10.0"
            xmlns="http://jfed.iminds.be/rspec/ext/jfed/1" y="185.00000000000003"/>
        <interface client_id="motor-2:if0">
            <ip address="192.168.0.1" netmask="255.255.255.0" type="ipv4"/>
        </interface>
    </node>
    <link client_id="link0">
        <component_manager name="urn:publicid:IDN+localhost+authority+cm"/>
        <interface_ref client_id="motor-2:if0"/>
        <interface_ref client_id="motor-1:if0"/>
        <link_type name="http://open-multinet.info/ontology/resource/link#lan"/>
    </link>
</rspec>
```
5. Click on "Topology Editor", click on "Run" > Name: firstTest > no project. It should look like this:
![](img/jfed_prepare.png)
6. Press on "Start Experiment", this should look like this:
![](img/jfed_init.png)
![](img/jfed_done.png)
![](img/jfed_slivers.png)
7. Now a topology of resources have been provisioned. Depending on the resource, the next phase is the control of the instances. This could be an SSH login to a VM or a managed control of the resources via FRCP or REST. One example is
```curl -kH "Accept: text/turtle" https://localhost:8443/native/api/resources/MotorGarage-1```
to get information about the MotorGarage resources. It's also possible to add and change information this way.
8. Finally, to release the resources again, click on "Terminate" in the GUI. This should look like this:
![](img/jfed_stop.png)

# New Adapter

To create and test a new resource adapter, follow this:

* Checkout the sources and go to the directory:
```git clone https://github.com/fiteagle/adapters/ && cd adapters```

* Create new adapter:
```./createNewAdapter.sh Coffeemachine coffee Coffee coffee```

* Test that it works:
```cd coffee && mvn test package```

* Deploy the adapter to a running FITeagle instance (or copy the file ```target/coffee.war``` to the proper directory):
```mvn wildfly:deploy```

* Provision and test the resource using the workflow above with the following RSpec:
```
<rspec type="request" xmlns="http://www.geni.net/resources/rspec/3"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.geni.net/resources/rspec/3 http://www.geni.net/resources/rspec/3/request.xsd ">
    <node client_id="coffee-1"
        component_id="urn:publicid:IDN+localhost+node+http%3A%2F%2Flocalhost%2Fresource%2FCoffeemachineGarage-1"
        component_manager_id="urn:publicid:IDN+localhost+authority+cm" component_name="Coffeemachine-1">
        <sliver_type name="http://open-multinet.info/ontology/resource/coffee#Coffee"/>
    </node>
</rspec>
```

# Configuration

## Folders

The following directories should have been created (depending on the type of chosen setup, some might be missing):

 * **adapters**: The southbound resource adaption layer.
 * **api**: A lightweight shared API specification for each FITeagle module.
 * **bootstrap**: Everything needed to get everything up and running as quick as possible. E.g., the script you executed above.
 * **core**: The core modules used in FITeagle. E.g., user management, reservations, configuration, authentication, ...
 * **integration-test**: Used for testing purposes, also includes a test certificate
 * **native**: Everything native to FITeagle that does not relate to other standards.
 * **server**: The running WildFly installation, log files, etc.
 * **sfa**: The SFA northbound delivery mechanism.
 * **tmp**: Downloaded binaries and configuration files. Acts also as a cache for the next setup.

## Setup certificate

For local testing a dummy server certificate had been created. In order to officially join a federation, you have to create a new one:

1. Edit the file ```bootstrap/bin/createNewServerCert.cfg``` 
2. Edit the file ```bootstrap/bin/createNewServerCert.sh``` 
3. Execute ```bootstrap/bin/createNewServerCert.sh``` using the password ```jetty6```
4. Execute ```cp ssl.keystore server/wildfly/standalone/configuration/jetty-ssl.keystore```) 
5. Restart FITeagle: ```./bootstrap/fiteagle.sh restartJ2EE```.
6. Test it by opening [https://localhost:8443](https://localhost:8443) and look at the certificate.
7. Send the public certificate to the federation operator

### Own certificate

For local testing a dummy server certificate had been created. It is located at ```integration-test/conf/cli.pem``` and the password is ```testing1```. In order to officially use a federation, you have to create a new by going to the Identity Provider of your federation.

### Trusted CAs

In order to configure which CAs are trusted wrt to user certificates, please have a look at the current list of CAs:

```keytool -keystore server/wildfly/standalone/configuration/jetty-ssl.truststore --storepass jetty6 -list```

## Setup meta information

To setup information about the testbed, edit the file ```~/.fiteagle/fiteagle.properties``` and ```~/.fiteagle/Federation.ttl```and change the name spaces to the one that applies to your setup.

Further information about the property files are documented [here](https://github.com/FITeagle/api/blob/master/README.md)

## Setup resources

A detailed guide on how to integrate new resources / services is shown on [on this wiki page](../How-to-write-an-adapter).