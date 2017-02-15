## Initial Setup

After a client connects to the server using io.connect (or similar depending on the platform). On initial connect, the socket's username will be set to an integer. In order to set the username and actually perform operations based on the game, the socket must send a 'join' message with the user's username. This will allow all of the following messages to run smoothly and as expected.

## Client Messages

The client can send various messages to the server to allow actions to occur.

### General
- 'join': Makes it so that the socket actually joins the system and sets the username. NOTE: Other operations won't work if this step doesn't happen.
    - Input: {"username": <username>}
    - Result: 'send client name', 'in room', 'game data'
- 'get client name': Makes a request for the username
    - Input: None
    - Result: 'send client name'
- 'disconnect': Disconnects the user from the socket. TODO
    - Input: might be a boolean saying whether to make user quit the game for good
    - Result: None
- 'chat message': Accepts a message from a client and dispatches the message to all clients in the game under the same host.
    - Input: string message
    - Result: 'chat message'

### Game Actions
- 'create game': Makes the requesting client the host of a new game
    - Input: None
    - Result: 'in game', 'updated games'
- 'stop hosting game': Deletes the game being hosted by the sending client and kicks out any people in the game.
    - Input: None
    - Result: 'kick game', 'updated games'
- 'join game': Joins the game of the host.
    - Input: String name of username of host.
    - Result: 'in room', 'updated games'
- 'leave game': Leaves the game of the client is in.
    - Input: None
    - Result: 'updated games'
- 'get games': Sends the listing of games to the client.
    - Input: None
    - Result: 'updated games'
- 'start game': Starts the game and generates the game board.
    - Input: None
    - Result: 'start game', 'game data'
- 'roll': Rolls the dice for the client.
    - Input: None
    - Result: 'draw bus pass', 'movement'
- 'mrmonopoly': Makes the client do a Mr. Monopoly action.
    - Input: None
    - Result: 'movement'
- 'jail': Handles a jail turn for the player
    - Input: JSON {pay: boolean}
    - Result: 'jail'
- 'teleport': The client teleports to the specified location
    - Input: JSON {location: <string name>}
    - Result: 'movement'
- 'rent': Charges rent based on the client's current location
    - Input: None
    - Result: 'rent'
- 'taxi': Lets the client take a taxi ride to a location
    - Input: JSON {location: <string name>}
    - Result: 'taxi'
- 'bus': Lets the client use a bus pass to move to a location
    - Input: JSON {pass: <bus pass name, location: <location name>}
    - Result: 'movement'
- 'trade': Executes a trade with another player 
    - Input: JSON object with 6 fields: player1 (name of first player in trade), player2 (name of second player in trade), properties1  (list of properties that the first player is trading), properties2 (list of properties that the second player is trading), wealth1 (money that first player is trading), and wealth2 (money that the second player is trading)
    - Result: 'trade'
- 'buy': Buys a property for the player
    - Input: JSON with fields player (name of player), location (name of location),price (price for the property) **only if auction**
    - Result: 'property bought'
- 'set houses': Sets houses to specific amounts on properties for the client
    - Input: JSON key property to preferred number of houses
    - Result: 'update houses'
- 'mortgage': Mortgages the properties for the client
    - Input: list of strings of properties to mortgage
    - Result: 'mortgage'
- 'mortgage': Unmortgages the properties for the client
    - Input: list of strings of properties to unmortgage
    - Result: 'unmortgage'
- 'up auction': Starts an auction for the property
    - Input: string name of property
    - Result: 'new auction'
- 'set auction price': Sets the auction price for the client
    - Input: numerical price to pay
    - Result: 'auction winner'
- 'draw fortune': Draws a fortune card for the client
    - Input: None
    - Result: 'special card'
- 'draw misfortune': Draws a misfortune card for the client
    - Input: None
    - Result: 'special card'
- 'use special card': Uses a fortune/misfortune card
    - Input: JSON card with all of the fields that were originally sent
    - Result: 'special card used'
- 'roll3': Performs a roll3 action for the client
    - Input: None
    - Result: 'roll3'
- 'squeeze': Performs a squeeze play action for the client
    - Input: None
    - Result: 'squeeze'
- 'end turn': Ends the turn for the client
    - Input: None
    - Result: 'next turn'
- 'get actions': Get actions for the player.
    - Input: JSON {player: <name>}
    - Result: 'actions'
- 'property info': Gets information about the property
    - Input: string name of property
    - Result: 'property info'
- 'rent info': Gets rent information about the property
    - Input: string name of property
    - Result: 'rent info'
- 'highest rent': States the current property with highest rent
    - Input: None
    - Result: 'highest rent'
- 'all locations': Gives information about all of the locations on the board
    - Input: None
    - Result: 'all locations'
- 'all unowned': Gives information about all unowned location on the board
    - Input: None
    - Result: 'all unowned'
- 'request game data': Requests the game data for the client
    - Input: None
    - Result: 'game data'


## Server Messages

TODO, but you can check out synchronizer.js to see what is going on with each message. It's reasonably documented