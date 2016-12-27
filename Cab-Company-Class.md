Description of cabCompany Class

##Properties:
- every cab company on the board
- extends property
- initializes each cab company with:
  - hasCabStand: boolean to determine if cab company has (true) a cab stand or not (false)
  - cabStandPrice: int cost per cab stand
  - interited attributed from [Property Class](https://github.com/4cade/AngryCartels/wiki/Property-Class)

##APIs
- **mortgage()**
  - Mortgages the property.
  - *Parameters*: N/A
  - *Change*: isMortgaged becomes true
  - *Return*: boolean true if property becomes isMortgaged, false if property already isMortgaged
- **addCabStand()**
  - Adds a cab stand to the cab company.
  - *Parameters:* N/A
  - *Changes:* makes hasCabStand true
  - *Returns:* boolean true if hasCabStand becomes true, false if property is mortgaged so cannot addCabStand
- **removeCabStand()**
  - Removes a cab stand from the cab company.
  - *Parameters:* N/A
  - *Changes:* makes hasCabStand false
  - *Returns:* boolean true if hasCabStand becomes false, false if property does not hasCabStand
- **getValue()**
  - Determines the total worth of this property (including cab stand)
  - *Parameters:* N/A
  - *Changes:* N/A
  - *Returns:* int worth value of the property determined by isMortgaged and hasCabStand
- **getRent(numOwned)**
  - Sees how much rent costs if this is landed on.
  - *Parameters:*
    - numOwned: int of number of other cab companies owned (0 < numOwned < 5)
  - *Changes:* N/A
  - *Returns:* int cost of rent dependent on whether the property isMortgaged and hasCabStand