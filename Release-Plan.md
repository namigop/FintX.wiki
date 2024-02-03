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

# v1.0 
- Status : Done
- Release Date : Jan 30, 2024


### Target Features 


1. Added support to import and export of request for Unary/Server/Duplex/Client Streaming methods.
2. Added support to create requests and save into a file. Request files (*.fxrq) are shown under the method (see above screenshot)
3. Changes to the folder containing the request files are synced to the app. Users can create, edit, delete request files via the OS (Finder, Windows explorer)
4. Copy-Paste (Ctrl/Cmd-C, Ctrl/Cmd-V) support for request (*.fxrq) files
5. Press F2 to rename a request file selected in the explorer tree
6. Added support to reopen the previous session
7. Added support for cancelling reading of response stream (for duplex and server streaming)
8. Display Trailer, Header and Status for async unary calls, client /server/duplex streaming
9. Blocking unary calls are executed in a background thread to avoid blocking the UI
10. Auto-save changes made to open tabs
11.UI Enhancements

# v2.0 
- Status : In Progress
- Release Date : Feb 29, 2024


### Target Features 
1. Add support for organizing test data using "projects"
2. Add support for exporting / importing test data between different FintX installations
3. Context menu to for the main treeview
4. Context menu for managing multiple tabs