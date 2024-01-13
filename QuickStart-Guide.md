## Steps
1. Add a client
    - Select a `proto file` or enter the http address of the `gRPC reflection service`
    - Enter a name for the gRPC client
   
<br/>

   <img src="https://github.com/namigop/FintX/blob/main/docs/AddClient.png" style="width: 70%; height: 70%">
   
3. `Click Okay`.  This will generate code for the gRPC client.
   - The generated code is then compiled into an assembly
   - The generated assembly is inspected and client methods are displayed in the explorer tree (left-side)
     
4. `Double-click on the method` to open it in a tab
5. `Double click on a node` on the request tree to edit it's value

   <img src="https://github.com/namigop/FintX/blob/main/docs/EditRequest.png" style="width: 70%; height: 70%">   

6. Click the Run button to invoke the gRPC service

   <img src="https://github.com/namigop/FintX/blob/main/docs/RequestResponse.png" style="width: 70%; height: 70%">

