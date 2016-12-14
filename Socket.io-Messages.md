All of the messages that will be sent between the client and the server.

## Client to Server
# General Requests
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
* 'stop hosting game': deletes the game being hosted by the current player and kicks out everyone
    - **Send:** no data
    - **Result:** all players in the game receive 'kick game' message. everyone receives 'updated games' message.
* 'join game': makes the client join the requested game
    - **Send:** string name of the host to join
    - **Result:** everyone receives 'updated games' message.
* 'leave game': makes the client leave the current game that he/she is in
    - **Send:** no data
    - **Result:** everyone receives 'updated games' message.
* 'get games': asks for all of the current games being hosted
    - **Send:** no data
    - **Result:** client receives 'updated games' message.
# Game Specific Requests (NOTE: In the future the responses will probably be more specific instead of just all of the game data)


## Server to Client