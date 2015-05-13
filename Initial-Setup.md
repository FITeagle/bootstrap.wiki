# Bootstrap

Installing, running and testing FITeagle 2 is as easy as executing:

    curl -fsSL fiteagle.org/bootstrap | bash -s init deployFT2 deployFT2sfa testFT2sfa

After about 3 to 10 minutes everything should work.

# Setup certificate

In order to officially join a federation, a proper certificate has to be created. For this edit the files ```bootstrap/bin/createNewServerCert.cfg``` and ```bootstrap/bin/createNewServerCert.sh``` and execute the later. 
Then, execute
```cp ssl.keystore server/wildfly/standalone/configuration/jetty-ssl.keystore``` and restart FITeagle by executing ```((todo))```.
Now the FITeagle should use the new certificate (can be checked using a browser).

# Setup meta information

# Setup resources