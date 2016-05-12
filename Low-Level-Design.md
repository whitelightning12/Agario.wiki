### Client Classes

* Blob
* Player (Inherits Blob) 
* Receiving (Ran in separate thread) 
* Send (Ran in separate thread) 

### Server Classes

* Receiving (Ran in separate thread) 
* Send (Ran in separate thread)

##Data Structures

| = separating two different categories or showing the beginning of a category  
/ = separating two different items in categories
, = separating two different values in items
\ = represents a tuple within an item (Example: Colour)
: = represents two different masses of the same player 
###Server
(food coords(cord_x,cord_y, mass(1 or 0))|All player properties(cord_x,cord_y,mass,clr)) 
[[[x,y,5],[x,y,5]],[[x,y,5],[x,y,5]]]

Example:
("x,y,m/x,y,m|300,245,50:250,245,40\255,255,255/600,150,200\255,255,255")
("200,400,0/100,350,1|300,245,50:250,245,40\255,255,255/600,150,200\255,255,255")
 
###Client
(eaten food coords(cord_x,cord_y,mass(1 or 0))|player properties(cord_x,cord_y,mass)|player clr(red,green,blue)|) [[[x,y,5],[x,y,5]],[[x,y,5],[x,y,5]]]
Example: ("200,400,0/100,350,1|300,245,50/600,150,200|255,255,255")