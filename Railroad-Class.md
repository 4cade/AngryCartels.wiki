Description of the Railroad Class

##Properties
- every railroad on the board
- extends Property
- initializes each railroad with:
  - hasTrainDepot: boolean to determine if railroad has (true) a train depot or not (false)
  - trainDepotPrice: int cost per train depot
  - inherited attributes from [Property Class](https://github.com/4cade/AngryCartels/wiki/Property-Class)

##APIs
- addTrainDepot()
  - Adds a train depot to the railroad.
  - *Parameters:* N/A
  - *Changes:* changes hasTrainDepot to true
  - *Returns:* N/A
- removeTrainDepot()
  - Removes a train depot from the railroad.
  - *Parameters:* N/A
  - *Changes:* changes hasTrainDepot to false
  - *Returns:* N/A
- getValue()
  - Determines the total worth of this property (including train depot)
  - *Parameters:* N/A
  - *Changes:* N/A
  - *Returns:* int value of property dependent on whether the property isMortgaged and hasTrainDepot
- getRent(numOwned)
  - Sees how much rent costs if this is landed on.
  - *Parameters:*
    - numOwned: int of number of other railroads owned (0 < numOwned < 5)
  - *Changes:* N/A
  - *Returns:* int value of rent dependent on whether the property isMortgaged and if is hasTrainDepot