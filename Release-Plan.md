# v0.1 - Initial Release
- Status : Completed
- Release Date : Dec 7, 2023

### Features 

#### GRPC Service Discovery
- Discovery using *.proto file
- Discovery using server reflection
- Automatic generation complied client assemblies
- Generates both synchronous and asynchronous methods
 
#### GRPC Service Method Ad-hoc Testing
- Support for Unary
- Support for Server Streaming
- Support for Client Streaming
- Support for Bi-directional (Duplex) Streaming
- Automatic generation of requests
- Provides an easy-to-use object editor for editing requests
- Support for call credentials
- Support for certificates (loading from files not yet supported)
        - use certificate file (In progress)
        - use from the certificate store
 
#### Others
- lovely UI :)
- Remember the history of tested gRPC services
- Displays the duration of method calls (log window)
- Plot the response times in a chart

# v0.2 
- Status : Done
- Release Date : Dec 15, 2024
### Features

1. Display the request as json. Allow switching between json and object (treeview) editor
2. Display the response as json
3. Edit the json request
4. (Unary) Save the request to a file (as json)
5. (Unary) Load the request

# v0.3 
- Status : In Progress
- Release Date : Jan 30, 2024


### Target Features 

1.  Added support for saving the request for Client Streaming, Duplex and Server streaming

