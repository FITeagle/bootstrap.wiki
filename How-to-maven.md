The maven repository is located [http://fiteagle.org/maven] (http://fiteagle.org/maven).


How to change the Parent pom that its changes are commited to the fiteagle repository:

1. Checkout the bootstrap repo
2. Change and commit the pom: git commit
3. Test the changes locally
3.1. mvn install
3.2. cd to/adapter
3.3. mvn test
4. Upload the bootstrap pom: mvn deploy

Now all the other modules will automatically download the new pom (you can also use mvn -U to enforce this)

Travis always fetches our api project from the maven repo at fiteagle.org/maven. So if you commit to some project which needs the api project but also made changes in the api project, you should first commit these changes and execute "mvn deploy" for the api project to upload the needed version.