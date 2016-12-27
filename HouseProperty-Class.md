Description of HouseProperty Class

##Properties
- applicable to every rentable, housable location on the board
- extends Property
- initializes property with:
  - houses: int value of houses on the property, 0 <= houses <= 6 (4 houses + 1 hotel + 1 skyscraper)
  - housePrice: int cost per house
  - inherited attributes from [Property Class](https://github.com/4cade/AngryCartels/wiki/Property-Class)

##APIs
- **mortgage()**
  - Mortgages the property.
  - *Parameters*: N/A
  - *Change*: isMortgaged becomes true
  - *Return*: boolean true if property becomes isMortgaged, false if property already isMortgaged
- **addHouse()**
  - Adds a house to the total number of houses on the property if the property's isMortgaged is false and if houses is less than 6
  - *Parameters:* N/A
  - *Changes:* increases houses by 1
  - *Returns:* boolean true if house increases by 1, false if house isMortgaged or if house has max amount of houses
- **removeHouse()**
  - Removes a house from the total number of houses on the property if the property has more than 0 houses
  - *Parameters:* N/A
  - *Changes:* decreases houses by 1
  - *Returns:* boolean true if house decreases by 1, false if house can not removeHouse
- **getValue()**
  - Determines the total worth of this property (including houses)
  - *Parameters:* N/A
  - *Changes:* N/A
  - *Returns:* int worth of the property based on whether it isMortgaged and how many houses the property has
- **getRent(monopoly)**
  - Sees how much rent costs if this is landed on.
  - *Parameters:*
    - monopoly: boolean indicating if this property is part of a monopoly
  - *Changes:* N/A
  - *Returns:* int value of rent depending on if the property isMortgaged and how many houses are on the property