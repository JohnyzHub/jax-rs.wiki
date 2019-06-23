Entity provider supplies mapping services between representations and their associated java types.
<br><br>[MessageBodyReader](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/MessageBodyReader.html) maps an http request entity body to method parameters.<br>
[MessageBodyWriter](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/MessageBodyWriter.html) maps the returned object to the http response entity body.<br><br>
In our example, we are creating the entity providers to support the custom MIME type "application/csv".
<br><br>[CSVMessageBodyReader.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/entityprovider/CSVMessageBodyReader.java)<br>
[CSVMessageBodyWriter.java](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/entityprovider/CSVMessageBodyWriter.java)
<br><br> **[@Provider](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/Provider.html)**: makes the entity providers to be discoverable by the JAX-RS during runtime. Optionally, these entity providers can also be registered manually to the [application configuration](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/config/ApplicationConfiguration.java) for the same purpose.
