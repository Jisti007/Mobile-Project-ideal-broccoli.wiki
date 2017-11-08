## Starting a new game

When a unit on the game map is tapped, it should then be "selected" and be able move to a different hex by tapping on the hex.

## Image

![](http://dontgodont.com/images/idealbroccoli/temp.png)

### Created by: Jaakko Tammela

  * 8.11.2017 / Version 0.1
  * Process
  * UI
  
### Prerequisites/conditions	

  * App has been launched
  * No game is currently active
  
### Use case description

  * 1	Player taps on new game in the Main Menu
  * 2   Player selects a game type (Survival, Scenario, Skirmish)
  * 3-A Survival mode is picked
  * 4-A A map is randomly generated, player turn starts
  * 3-B Scenario mode is picked
  * 4-B A list containing different scenarios appears, player picks one
  * 5-B Scenario is loaded with specific hex-setup, player turn starts
  * 3-C Skirmish mode is picked
  * 4-C Player selects between AI and human opponent (hot-seat multiplayer)
  * 5-C A map is randomly generated, player 1 turn starts
  * 6-C Player 1 turn ends, either AI or Player 2 turn starts
  
### Exceptions

N/A

### End result	

Game with selected gamemode starts.

### Usage frequency

User would most likely start 1-5 games depending on the game length and the user's enjoyment of the game.

### Other requirements

N/A

# Source

This document is based on [JHS-recommendations](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173) and created initially by [NarsuMan](https://github.com/narsuman).