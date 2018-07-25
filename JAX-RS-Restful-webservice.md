    This sample application has covered the below features

        1)Creating user defined exception
        2)Registering existing exceptions to the restul service
        3)Server sent events
        4)Various HTTP methods
        5)Deploying war file directly to the autodeploy folder of the application server.
        6)Mapping JSON to the POJO in the restful request using 'jersey-media-moxy' jar.

    To list the documentation of this service:
         deploy the service to either payara or openliberty and access:
               http://localhost:8080/openapi  

    Rest end points: 

        GET:   http://localhost:8080/moviedirectory/rest/directoryservice
                 Headers:content-type - application/json

        POST: http://localhost:8080/moviedirectory/rest/directoryservice/movie
                 Headers:content-type - application/json
                 Body: {
                        	"number":"3",
                        	"title":"Matrix"
                       }

        PUT:   http://localhost:8080/moviedirectory/rest/directoryservice/movie
                 Headers:content-type - application/json
                 Body: {
                        	"number":"3",
                        	"title":"Matrix-Reloaded"
                       }

        GET:   http://localhost:8080/moviedirectory/rest/directoryservice/price/0
                 Headers:content-type - application/json
