JavaScript Object in the backend for managing the state of the game.

gameData: {
	"players" : [player, player, player, etc.],
	"owned": {
		spotName: false/player that owns it,
                spotName: false/player that owns it, etc.
	},
	"color": {
		colorOfSet: [propertyInColorSet],
                colorOfSet: [propertyInColorSet], etc.
	},
	"houses": # of houses left for purchase,
	"hotels": # of hotels left for purchase,
	"skyscrapers": # of skyscrapers left for purchase,
	"turnOrder": [playerIndex, playerIndex, etc.], // order of players' turns with index into self.players
	"turnIndex": indexInTurnOrder, // says index of the player in turnOrder who is going
	"doubleCount": number, // says how many times the current player has rolled doubles, used for tracking if should be jailed
	"issues": [issue]
}

player: {
	"name": String,
	"money": int,
	"property": [property],
	"busTickets": [busTicket],
	"getOutOfJails": number,
	"forward": boolean,
	"location": current location of the player,
	"railroad": states whether the user is on the upper track of a railroad
}