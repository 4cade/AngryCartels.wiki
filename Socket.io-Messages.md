All of the messages that will be sent between the client and the server.

## Client to Server
* 'get client name': request for the name of the client
    - **Send:** no data
    - **Result:** client receives 'send client name' message

* 'disconnect': notify server that the client is disconnecting. 
    - **Send:** no data
    - **Result:** none
* 'chat message': send an instant message to the message log of the current game
    - **Send:** String message
    - **Result:** all clients in game recieve 'chat message' message
* 'create game': makes the client the host of a new game
    - **Send:** no data
    - **Result:** everyone receives 'updated games' message.


## Server to Client