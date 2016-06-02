##Classes
###Client

* Blob
* Player (Inherits Blob) 
* Receiving (Ran in separate thread) 
* Send (Ran in separate thread) 

### Server

* Receiving (Ran in separate thread) 
* Send (Ran in separate thread) 

---
---

##Data Structure
###Legend

| = separating two different categories or showing the beginning of a category     
/ = separating two different items in categories   
, = separating two different values in items   
; = separates properties of a player that are constant no matter how many blobs(colour, name)  
: = separates two different blobs of the same player    

---
###Server
(food1properties/food2properties|p1blob1properties:p1blob2properties;p1colour;p1name/p2properties;p2colour;p2name)   

(food1x,food1y,food1type/food2x,food2y,food2type|p1x(blob1),p1y(blob1),p1mass(blob1):p1x(blob2),p1y(blob2),p1mass(blob2);p1colour;p1name/p2x,p2y,p2mass;p2colour;p2name)   

Format example:   
encoded: "x,y,t/x,y,t|x,y,m:x,y,m;r,g,b/x,y,m;r,g,b;'name'"   
decoded: [[x,y,t],[x,y,t]] and [[[x,y,m],[x,y,m],(r,g,b)],[[x,y,m],[x,y,m],(r,g,b),'name']] 

---
###Client
(eatenfood1properties/eatenfood2properties|selfblob1properties:selfblob2properties;selfcolour;name)   

(food1x,food1y,food1type/food2x,food2y,food2type|x(blob1),y(blob1),mass(blob1):x(blob2),y(blob2),mass(blob2);selfcolour;name)   

Format example:   
encoded: "x,y,t/x,y,t|x,y,m:x,y,m;r,g,b;'name'"   
decoded: [[x,y,t],[x,y,t]] and [[x,y,m],[x,y,m],(r,g,b),'name']

---

###Server Logic

* Server creates list of all food blobs on map
* Server starts listening on port
* Server starts sending out all food blobs data (does not have any player info at this point)
* Server continuously reads queue as long as it is not empty
* if player IP sent with message is not in player info list it adds the player to the list
* if player IP sent with message is in player info it will update its information in the master list]

###Client Logic

* Client creates player object
* Client starts to send its information to the server
* Client starts to receive information on other players and draws itself and other players that are on its screen  

---
---

##Coordinate system  

The current plan is to divide the play window into square segments (500x500 pixels per quadrant) and instead of sending the entire list of food to all clients, we will send only the smaller lists of food from the quadrants surrounding the player. This should be a more efficient system and will reduce the amount of resources used by eliminating food from being displayed outside of the players field of view.

![](https://lh5.googleusercontent.com/-5gogrwirH10/V1BCQ-4A6NI/AAAAAAAAAEI/YxH3ODpEFqcAWrZK1PGSSpejJdH5dyYJQCL0B/w420-h465-no/6x6grid.png) 

![](http://poster.keepcalmandposters.com/3138988.jpg) 

![](https://cdn.meme.am/instances/500x/37412734.jpg)