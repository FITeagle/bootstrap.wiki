# Setup Eclipse

It is not needed to use Eclipse, but recommended.

 1. Download Eclipse classic: ​http://www.eclipse.org/downloads
 1. Install plugins via the market place
   1. EGit
   1. m2e
   1. Infinitest
   1. EclEmma
 1. Generate or Load SSH Key
   1. Preferences > General > Network Connections > SSH2 > General
     1. Point SSH2 home to your local ssh directory
     1. If a private key exists, which shall be used enter its name in Private key field
   1. Preferences > General > Network Connections > SSH2 > Key Management
     1. If a new key shall be generated > Generate RSA Key..
     1. Otherwise: Load Existing Key ...
 1. Publish SSH Public Key to github.com: github.com > Account settings > SSH Keys > Add SSH Key
 1. Setup Maven integration
   1. Preferences > Maven > Discovery > Open Catalog > m2e-egit > install
   1. Preferences > Team > Git > Projects > Auto share projects located in a git repository
 1. Checkout code
   1. Window > Open Perspective > Java
   1. File > Import > Maven > Check out Maven projects from SCM > git: git@github.com:tubav/fiteagle.git > Finish
