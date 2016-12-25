Description of Utility Class

##Properties
- every utility on the board
- extends Property
- initializes each ulility with:
  - inherited attributes from [Property Class](https://github.com/4cade/AngryCartels/wiki/Property-Class)

##APIs
- getRent(numOwned, dice)
  - determines rent cost based on the product of rent and pips on rolled dice
  - *Parameters:*
    - numOwned: int of number of other utilities owned
    - dice: int number of pips on the dice rolled
  - *Changes:* N/A
  - *Returns:* int rent cost dependent on the number of other utilities owned and how many pips appear on the dice
