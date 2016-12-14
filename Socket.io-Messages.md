All of the messages that will be sent between the client and the server.

## Client to Server
#### General Requests
* 'get client name': Request for the name of the client
    - **Send:** No Data
    - **Result:** Client receives 'send client name' message
* 'disconnect': Notify server that the client is disconnecting. 
    - **Send:** No Data
    - **Result:** None
* 'chat message': Send an instant message to the message log of the current game
    - **Send:** String message
    - **Result:** All clients in game recieve 'chat message' message
* 'create game': Makes the client the host of a new game
    - **Send:** No Data
    - **Result:** Everyone receives 'updated games' message
* 'stop hosting game': Deletes the game being hosted by the current player and kicks out everyone
    - **Send:** No Data
    - **Result:** All players in the game receive 'kick game' message. everyone receives 'updated games' message
* 'join game': Makes the client join the requested game
    - **Send:** String name of the host to join
    - **Result:** Everyone receives 'updated games' message.
* 'leave game': Makes the client leave the current game that he/she is in
    - **Send:** No Data
    - **Result:** Everyone receives 'updated games' message.
* 'get games': Asks for all of the current games being hosted
    - **Send:** No Data
    - **Result:** Client receives 'updated games' message.

#### Game Specific Requests (NOTE: In the future the responses will be more specific instead of all of the game data)
* 'start game': Starts the game that is being hosted
    - **Send:** No Data
    - **Result:** All clients in game receive 'start game' message. All clients in game receive 'game data' message.
* 'set order': Sets the turn order of all of the players in the game, TODO decide if this is meaningless and later just integrate it as being part of the game data to begin with
    - **Send:** No Data
    - **Result:** All clients in game receive 'game data' message.
* 'roll': the client rolls the dice
    - **Send:** No Data
    - **Result:** All clients in game receive 'movement' message. Client receives 'actions' message.
* 'mrmonopoly': Triggers Mr. Monopoly for the the client
    - **Send:** No Data
    - **Result:** All clients in game receive 'movement' message. Client receives 'actions' message.
* 'rent': Charges rent to the client.
    - **Send:** JSON object with 2 fields: property (name of the property to charge) and player (name of the player to pay)
    - **Result:** All clients in game receive 'rent' message.
* 'trade': Executes a trade with another player under the conditions specified.
    - **Send:** JSON object with 6 fields: player1 (name of first player in trade), player2 (name of second player in trade), properties1  (list of properties that the first player is trading), properties2 (list of properties that the the second player is trading), wealth1 (money that first player is trading), and wealth2 (money that the second player is trading)
    - **Result:** All clients in game receive 'trade' message.






## Server to Client