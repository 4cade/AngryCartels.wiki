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
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 
- '': 
    - Input:
    - Result: 