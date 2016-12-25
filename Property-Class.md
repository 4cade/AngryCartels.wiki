Description of the Property Class

##Properties
- every rentable location on the board
- extends Place along with all its attributes
- initializes each place with:
  - group: int categorizing the properties into groups based on color and type
  - rent: list of rent prices which vary depending on houses, depots, stands, or dice rolls
  - mortgageValue: int price of the property when mortgaged
  - cost: int price of the property which is 2*mortgageValue
  - owner: string name of the property's owner
  - isMortgage: boolean determining if the property is mortgaged (true) or not (false)
  - inherited attributes from [Place](https://github.com/4cade/AngryCartels/wiki/Place-Class)

##APIs
- **setOwner(owner)** 
  - Sets the owner of the property to the owner.
  - *Parameters:*
    - owner: the new owner of the property
  - *Changes:* the owner of the property becomes owner
  - *Returns:* boolwan true if new owner is set, false if owner is already the owner
- **mortgage()**
  - Mortgages the property.
  - *Parameters:* N/A
  - *Changes:* isMortgaged becomes true
  - *Returns:* boolean true if property becomes isMortgaged, false if property already isMortgaged
- **unmortgage()**
  - Unmortgages the property.
  - *Parameters:* N/A
  - *Changes:* isMortgaged becomes false
  - *Returns:* boolean true if property becomes not isMortgages, false if property already not isMortgaged
- **getValue()**
  - Determines the total worth of the property, often overridden by child classes.
  - *Parameters:* N/A
  - *Changes:* N/A
  - *Returns:* int worth of property depending on whether property isMortgaged or not