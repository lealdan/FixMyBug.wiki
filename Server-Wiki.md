#Overview
The server-side code specified in the **gs-rest-server** directory contains a simple java REST server and some helper classes to aid in processing requests from a java client.

##Classes
* FixMyBugController.java: A simple java REST controller that maps requests to a method specified in the URL. When a request is made to the server running on port 8080, this controller processes the request and returns desired data.
* ServerRequest.java: The wrapper object containing all data that will be sent to the server when a bug fix is requested. The object contains a String of buggy code and an error message.
* DatabaseEntry.java: A wrapper object that holds data that is returned from the server. It replicates our the master table table structure and holds an (id, errorType, buggyCode, fixedCode, and a count). 
