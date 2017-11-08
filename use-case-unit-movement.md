## Unit movement

When a unit on the game map is tapped, it should then be "selected" and be able move to a different hex by tapping on the hex.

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
  * 2	Unit is highlighted with a graphic, meaning that he is "currently selected"
  * 3	Player taps on a hex that is different to the one that the unit is currently on
  * 4	A path appears from the unit to the selected hex
  * 5	Player taps on the same hex again
  * 6   Unit moves to the selected hex

### Exceptions

  * E1  The selected hex is a water hex
  * E2  After step 4, player taps on a different hex than the one he tapped before. In this case, a path will appear to the newly tapped hex
	
### End result	

Unit is moved from hex A to hex B.

### Usage frequency

Units are moved hundreds of times per single game.

### Other requirements

N/A

# Source

This document is based on [JHS-recommendations](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173) and created initially by [NarsuMan](https://github.com/narsuman).