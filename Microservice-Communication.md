Q:
"all services should set their filter to receive Discover messages". What does this mean? Micro services import and use the jms.MessageListener() to listen to all circulated messages and filter them using a local method within the class.

A:
we've to start with an approach (which we can optimize later on). My proposal is that all services listen to the message bus and set a very rough filter. See https://github.com/FITeagle/core/blob/master/repo/src/main/java/org/fiteagle/core/repo/dm/ResourceRepositoryMDB.java#L23 how to do this.
So the general idea is, that FITeagle2 just work on a large graph and updates (INFORM messages) are persisted in a triple store. Examples:

 - An information pushing service (e.g. OMSP northbound service or an southbound adapter ) pushes RDF updates as an INFORM message to the message bus. A receiving service listens to INFORM messages to update the graph (e.g. an RDF storage westbound service) or to push the information to external services (e.g. an OMSP eastbound service)
 - An information pulling service (e.g. REST GET method) pushes RDF queries as a REQUEST message to the message bus. A receiving service listens to REQUEST messages and pushes the according information as an INFORM message (e.g. an RDF storage westbound service) 
 - An information/resource creating service (e.g. REST PUT method) pushes a new RDF graph as a CREATE message to the message bus. A receiving service listens to CREATE messages to instantiate the resources and pushes according information as an INFORM message (e.g. a motor garage adapter) 
 - An information configuration service (e.g. REST POST method) pushes a new RDF graph as a CONFIGURE message to the message bus. A receiving service listens to CONFIGURE messages to change information of an instance and pushes according updated information as an INFORM message (e.g. a motor garage adapter)
 - An information/resource deleting service (e.g. REST DELETE method) pushes a new RDF graph (probably only the URI of the instance) as a RELEASE message to the message bus. A receiving service listens to RELEASE messages to remove the resources and pushes according information as an INFORM message (e.g. a motor garage adapter) 
 - An internal service push a short DISCOVER message and all deployed services should return an INFORM message that provide their RDF representation
