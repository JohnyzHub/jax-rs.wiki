<h3> Restful Webservices</h3>

**Application**  
            
javax.ws.rs.core.Application is a deployment agnostic abstract class provided by JAX-RS for configuring and registering the components of a JAX-RS application and it's also used to supply additional metadata to the application. 
Application subclasses can be annotated with @ApplicationPath, defining the base URI for the JAX-RS resource classes (classes annotated with @Path). Application subclasses are instantiated once when the web application starts and they are managed by the JAX-RS runtime.
<br>If no resource classes or providers are registered, the JAX-RS runtime will scan the classpath for JAX-RS components and will register them automatically. But registering the required resources manually is strongly encouraged.

  This sample application has covered the below features

- Creating user defined exception
- Registering existing exceptions to the restul service
- Server sent events
- Various HTTP methods
- Deploying war file directly to the autodeploy folder of the application server.
- Mapping JSON to the POJO in the restful request using 'jersey-media-moxy' jar.

To list the documentation of this service:

deploy the service to either payara or openliberty and access:
     [http://localhost:8080/openapi](http://localhost:8080/openapi)  

       Rest end points: 

        GET:   http://localhost:8080/moviedirectory/rest/directory
                 Headers:content-type - application/json

        POST: http://localhost:8080/moviedirectory/rest/directory/movie
                 Headers:content-type - application/json
                 Body: {
                        	"number":"3",
                        	"title":"Matrix"
                       }

        PUT: http://localhost:8080/moviedirectory/rest/directory/movie
                 Headers:content-type - application/json
                 Body: {
                        	"number":"3",
                        	"title":"Matrix-Reloaded"
                       }

        GET: http://localhost:8080/moviedirectory/rest/directory/price/0
                 Headers:content-type - application/json

       Server Sent Events(SSE):
               http://localhost:8080/moviedirectory/rest/events/read


**sub-resource locator**:

   Sub-resource locator is a concept of plumbing a service(eg:ActorInventory) 
   as a sub-resource to another service(eg:MoveDirectoryRestService).
   This feature supports dynamic dispatching.

          ArtistInventory.class
          TechnicianInventory.class

   Note: The @Path annotation on the sub-resource(eg:ArtistInventory.class) is optional 
           and application just ignores it. 
       
       POST: http://localhost:8080/moviedirectory/rest/directory/inventory/artist
              Headers:content-type - application/json
              parameters: name:kate winslet
                          movie:titanic
      
       GET: http://localhost:8080/moviedirectory/rest/directory/inventory/artist
              Headers:content-type - application/json
              parameters: name:kate winslet
                    