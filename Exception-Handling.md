Exceptions can be handled in restful web services, as described below
1) By throwing the subclass of [WebApplicationException](https://docs.oracle.com/javaee/7/api/javax/ws/rs/WebApplicationException.html)
2) Create an exception by extending WebApplicationException, and throw it.
3) Using [ExceptionMapper](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/ExceptionMapper.html)

**ExceptionMapper**:
   
Below are the steps to create an exception mapper for any existing exception.

1. Create a mapper class for the exception(eg:[ArithmeticException](https://docs.oracle.com/javase/8/docs/api/java/lang/ArithmeticException.html)) by implementing [ExceptionMapper](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/ExceptionMapper.html)
2. Override the toResponse method of [ExceptionMapper](https://docs.oracle.com/javaee/7/api/javax/ws/rs/ext/ExceptionMapper.html)
3. Register this new [exception mapper class](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/exception/ArithmenticExceptionMapper.java) to the [application configuration](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/config/ApplicationConfiguration.java)
    
    When the application results in the ArithmeticException anytime during the execution, the response defined in the inherited [exception mapper class](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/exception/ArithmenticExceptionMapper.java) will be returned to the client.

Example erroneous response resulted by [ArithmenticExceptionMapper](https://github.com/JohnyzHub/jax-rs/blob/master/moviedirectory/src/main/java/com/javaee/ws/restful/service/exception/ArithmenticExceptionMapper.java)

         403 Bad Request   
	       
               {
                  "code": "ERR-????",
                  "type": "General Error",
                  "message": "/ by zero"
               }




     