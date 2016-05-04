### Purpose and Goal:

The goal of Agar.io is to make a multiplayer platform for friends and family to interact. The game is a persistent multiplayer experience that evolves over time depending on the player's choices. It is also a team building exercise to test your ability to work with others.

### Specifications:

### Hardware/Platform:
* Windows PC running python 2.7.9
* Keyboard and Mouse
* Local Network connection

### Modules Used:
* Pygame for python 2.7.9

### Authentication/Login/Security:
* Optional password protection

### User Interface:
* Main Menu:
    * Name, Server Port, Password
* Options Menu:
    * Size of Window

### Internal Interfaces:
* Server Tracks:
    * Name, Mass (Size), Position (x,y), Scoreboard

### External Interfaces:
* Blob moves in direction of mouse location
* Space Bar splits
* W-key Shoots small mass

### Architecture:
* Client/Server based
* Data-Centric
* Server takes in and broadcasts to players all information required

### Data:
