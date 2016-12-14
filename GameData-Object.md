JavaScript Object in the backend for managing the state of the game.

## GameData Fields:
* players : [player, player, player, etc.], list of player objects
* owned: { spotName: false/player that owns it }
* color: { colorOfSet: [propertyInColorSet] }
* houses: number of houses left for purchase
* hotels: number of hotels left for purchase
* skyscrapers: # of skyscrapers left for purchase,
* turnOrder: [playerIndex, playerIndex, etc.], order of players' turns with index into self.players
* turnIndex: indexInTurnOrder, says index of the player in turnOrder who is going
* doubleCount": number, says how many times the current player has rolled doubles, used for tracking if should be jailed
* issues: [issue, issue, etc.], strings that say if something is wrong with the data contained inside and if it violates any invariants

## Player Object
* name: String
* money: int
* property: [property, property, etc.], properties that the player owns
* busTickets: [busTicket, busTicket, etc.], busTickets that the player owns
* getOutOfJails: number of Get Out of Jail Free cards that the player has
* forward: boolean that is true if the player is moving in the forward direction
* location: current location of the player,
* railroad: states whether the user is on the upper track of a railroad