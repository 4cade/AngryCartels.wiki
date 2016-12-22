The client and server communicate through socket.io messages. Each message will have a String specifying the type of message and will have some data attached to it (often in the form of JSON).

## Client to Server
#### General Requests
* **'get client name':** Request for the name of the client
    - **Send:** No Data
    - **Result:** Client receives 'send client name' message
* **'disconnect':** Notify server that the client is disconnecting. 
    - **Send:** No Data
    - **Result:** None
* **'chat message':** Send an instant message to the message log of the current game
    - **Send:** String message
    - **Result:** All clients in game recieve 'chat message' message
* **'create game':** Makes the client the host of a new game
    - **Send:** No Data
    - **Result:** Everyone receives 'updated games' message
* **'stop hosting game':** Deletes the game being hosted by the current player and kicks out everyone
    - **Send:** No Data
    - **Result:** All players in the game receive 'kick game' message. everyone receives 'updated games' message
* **'join game':** Makes the client join the requested game
    - **Send:** String name of the host to join
    - **Result:** Everyone receives 'updated games' message.
* **'leave game':** Makes the client leave the current game that he/she is in
    - **Send:** No Data
    - **Result:** Everyone receives 'updated games' message.
* **'get games':** Asks for all of the current games being hosted
    - **Send:** No Data
    - **Result:** Client receives 'updated games' message.

#### Game Specific Requests
* **'start game':** Starts the game that is being hosted
    - **Send:** No Data
    - **Result:** All clients in game receive 'start game' message. All clients in game receive 'game data' message.
* **'set order':** Sets the turn order of all of the players in the game, TODO decide if this is meaningless and later just integrate it as being part of the game data to begin with
    - **Send:** No Data
    - **Result:** All clients in game receive 'game data' message.
* **'roll':** the client rolls the dice
    - **Send:** No Data
    - **Result:** All clients in game receive 'movement' message. Client receives 'actions' message.
* **'mrmonopoly':** Triggers Mr. Monopoly for the the client
    - **Send:** No Data
    - **Result:** All clients in game receive 'movement' message. Client receives 'actions' message.
* **'rent':** Charges rent to the client.
    - **Send:** JSON object with 2 fields: property (name of the property to charge) and player (name of the player to pay)
    - **Result:** All clients in game receive 'rent' message.
* **'trade':** Executes a trade with another player under the conditions specified.
    - **Send:** JSON object with 6 fields: player1 (name of first player in trade), player2 (name of second player in trade), properties1  (list of properties that the first player is trading), properties2 (list of properties that the the second player is trading), wealth1 (money that first player is trading), and wealth2 (money that the second player is trading)
    - **Result:** All clients in game receive 'trade' message.
* **'buy property':** Buys the property for the client
    - **Send:** JSON object with 4 possible fields: property (name of the property to buy), player (name of the player buying the property), *optional* auction (true if the property was auctioned off), *optional* price (price paid for the auctioned property)
    - **Result:** All clients in game receive 'property bought' message.
* **'buy house':** Buys a house on the property for the client
    - **Send:** JSON object with 2 fields: property (name of the property to add house to) and player (name of the player buying the house)
    - **Result:** All clients in game receive 'update houses' message.
* **'sell house':** Sells a house on the property for the client
    - **Send:** JSON object with 2 fields: property (name of the property to take house from) and player (name of the player selling the house)
    - **Result:** All clients in game receive 'update houses' message.
* **'mortgage':** Mortgages a property for the client
    - **Send:** JSON object with 2 fields: property (name of the property to mortgage) and player (name of the player mortgaging)
    - **Result:** All clients in game receive 'mortgage' message.
* **'up auction':** Starts an auction in the game for the property
    - **Send:** String name of property to be put up for auction
    - **Result:** All clients in game receive 'new auction' message.
* **'set auction price':** Sets the auction price in the current auction for the client
    - **Send:** Number price to bid for
    - **Result:** All clients in game receive 'new auction price' message. If all votes are in, all clients receive 'auction winner' message.
* **'draw chance':** Draws a chance card for the client
    - **Send:** No Data
    - **Result:** **TODO**
* **'draw community chest':** Draws a community chest card for the client
    - **Send:** No Data
    - **Result:** **TODO**
* **'end turn':** Ends the turn of the client
    - **Send:** No Data
    - **Result:** All clients in game receive 'game data' message.
* **'property info':** Get information about the specified property.
    - **Send:** String name of property
    - **Result:** Client receives 'property info' message.
* **'rent info':** Gets rent information about the specified property.
    - **Send:** String name of property
    - **Result:** Client receives 'rent info' message.
* **'highest rent':** Gets which property currently costs the most money to land on.
    - **Send:** No Data
    - **Result:** Client receives 'highest rent' message.
* **'all locations':** Gets information about all of the locations on the board.
    - **Send:** No Data
    - **Result:** Client receives 'all locations' message.
* **'all unowned':** Gets information about all of the unowned locations on the board.
    - **Send:** No Data
    - **Result:** Client receives 'all unowned' message.
* **'request game data':** Get all of the game data for the client.
    - **Send:** No Data
    - **Result:** Client receives 'game data' message.

## Server to Client
#### NOTE: In the future the many responses will be more specific instead of sending all of the game data
* **'send client name':** String username of the client.
* **'chat message':** String message.
* **'updated games':** JSON object mapping host usernames to object of host -> username and players -> list of player usernames
* **'updated games':** JSON object mapping host usernames to object of host -> username and players -> list of player usernames
* **'start game':** No Data
* **'game data':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'movement':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'actions':** list of Strings of actions that should be taken which can include {"nothing", "mrmonopoly"}
* **'rent':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'trade':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'property bought':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'update houses':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'mortgage':** JSON object with all of the data as specified [here](https://github.com/4cade/AngryCartels/wiki/GameData-Object)
* **'new auction':** JSON of property info about the property being auctioned. JSON containing fields name (String property name), rent (list of number price progression based on houses), mortgage (number amount that it can be mortgaged for), price (number amount it costs to buy the property), type (kind of property it is, ie. railroad), owner (false if unowned, otherwise name of owner)
* **'new auction price':** JSON with fields player (String name) and price (number).
* **'auction winner':** String name of the winner of the auction
* **'property info':** JSON containing fields name (String property name), rent (list of number price progression based on houses), mortgage (number amount that it can be mortgaged for), price (number amount it costs to buy the property), type (kind of property it is, ie. railroad), owner (false if unowned, otherwise name of owner)
* **'rent info':** Number amount of the cost of rent for the property
* **'highest rent':** Name of the property with the highest rent
* **'all locations':** List of Strings of the names of all of the locations on the board
* **'all unowned locations':** List of Strings of the names of all of the locations on the board that are unowned