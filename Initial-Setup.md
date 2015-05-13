# Firewall Setup

Allow incoming TCP connections to port ```8443``` (SSL). In particular disallow access to TCP port ```9990```.

# Bootstrap

Installing, running and testing FITeagle 2 is as easy as executing:

    curl -fsSL fiteagle.org/bootstrap | bash -s init deployFT2 deployFT2sfa testFT2sfa

After about 3 to 10 minutes everything should work.

# Setup certificate

In order to officially join a federation, a proper certificate has to be created. For this edit the files ```bootstrap/bin/createNewServerCert.cfg``` and ```bootstrap/bin/createNewServerCert.sh``` and execute the later using the password ```jetty6```. 
Then, copy one file (```cp ssl.keystore server/wildfly/standalone/configuration/jetty-ssl.keystore```) and restart FITeagle (```./bootstrap/fiteagle.sh restartJ2EE```).
Now the FITeagle should use the new certificate. Test it by opening [https://localhost:8443](https://localhost:8443) and look at the certificate.

# Setup meta information

First, edit the file ```.fiteagle/fiteagle.properties``` and change the name spaces to the one that applies to your setup.

# Setup resources