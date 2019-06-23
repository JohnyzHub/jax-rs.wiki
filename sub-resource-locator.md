   Sub-resource locator is a concept of plumbing a service(eg:[ArtistInventory](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/subresource/ArtistInventory.java) 
   as a sub-resource to another service(eg:[MoveDirectoryService](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/MovieDirectoryService.java)).
<br>This feature supports dynamic dispatching(using [factory pattern](https://www.oodesign.com/factory-pattern.html))

[Inventory.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/subresource/Inventory.java)<br>
  <t>[ArtistInventory.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/subresource/ArtistInventory.java)<br>
  <t>[TechnicianInventory.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/subresource/TechnicianInventory.java)

   Note: The @Path annotation on the sub-resource(eg:[ArtistInventory.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/subresource/ArtistInventory.java)) is optional 
and application just ignores it while resolving url for sub-resource. 
       
       POST: http://localhost:8080/moviedirectory/rest/directory/inventory/artist
              Headers:content-type - application/json
              parameters: name:kate winslet
                          movie:titanic
      
       GET: http://localhost:8080/moviedirectory/rest/directory/inventory/artist
              Headers:content-type - application/json
              parameters: name:kate winslet

