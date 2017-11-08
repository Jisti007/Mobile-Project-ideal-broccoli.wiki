## Unit interaction

When if a unit is moved to a hex which contains an enemy, it should initiate a fight and determine a winner.

## Image

![](http://dontgodont.com/images/idealbroccoli/temp.png)

### Created by: Jaakko Tammela

  * 8.11.2017 / Version 0.1
  * Process
  * Unit mechanics
  
### Prerequisites/conditions	

  * App has been launched
  * A game is currently active
  * It is the player's turn
  * Player owns any unit
  
### Use case description

  * 1	Player taps on a unit that in controlled by him
  * 2	Player taps on a hex that has an enemy unit in it
  * 3	Player taps again to move the unit to the hex
  * 4	Player unit and enemy unit stats are compared
  * 5   The unit with the better stats wins and gets to remain in the hex and gain experience
  * 6   The unit who lost is destroyed
  
### Exceptions

N/A
    
### End result	

Player unit fights an enemy unit and wins or loses depending on both units' stats

### Usage frequency

Fights between units should happen between 20-100 times in a single game depending on it's length.

### Other requirements

N/A

# Source

This document is based on [JHS-recommendations](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173) and created initially by [NarsuMan](https://github.com/narsuman).