JavaScript Object in the backend for managing the state of the game.

## GameData Fields:
* players : [player, player, player, etc.], list of player objects
* owned: { spotName: false if unowned, otherwise name of player that owns it }
* color: { colorOfSet: [propertyInColorSet] }
* houses: number of houses left for purchase
* hotels: number of hotels left for purchase
* skyscrapers: # of skyscrapers left for purchase,
* turnOrder: [playerIndex, playerIndex, etc.], order of players' turns with index into self.players
* turnIndex: indexInTurnOrder, says index of the player in turnOrder who is going
* doubleCount": number, says how many times the current player has rolled doubles, used for tracking if should be jailed
* freeParking: number, amount of money gained from landing on free parking
* message: string, any messages pertaining to changes made by some functions
* movedTo: [location, location, etc], list of locations (string) that the previous player landed on to get to the current location
* recentLocation: last location that a player moved to
* lastOdd: true if the last roll was odd
* canRoll: true if the current player can still roll
* rolled: [num, num, num or string], the 3 dice that were rolled on the last roll. Note: 3rd die is special and can be 1,2,3, "mrmonopoly", or "gainbusticket"
* issues: [issue, issue, etc.], strings that say if something is wrong with the data contained inside and if it violates any invariants

## Player Object
* name: String
* money: int
* property: {property: true if not mortgaged}, properties that the player owns
* busTickets: {busTicket: quantity (int)}, busTickets that the player owns
* getOutOfJails: number of Get Out of Jail Free cards that the player has
* forward: boolean that is true if the player is moving in the forward direction
* location: String, current location of the player,
* railroad: states whether the user is on the upper track of a railroad