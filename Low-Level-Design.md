##Classes
### Client

* Blob
* Player (Inherits Blob) 
* Receiving (Ran in separate thread) 
* Send (Ran in separate thread) 

### Server

* Receiving (Ran in separate thread) 
* Send (Ran in separate thread)

##Data Structures

| = separating two different categories or showing the beginning of a category     
/ = separating two different items in categories   
, = separating two different values in items   
; = represents a tuple within an item (Example: Colour)   
: = separates two different blobs of the same player    

###Server

(food coords(cord_x,cord_y, mass(1 or 0))|All player properties(cord_x,cord_y,mass,clr))  

(food1properties/food2properties|p1blob1properties:p1blob2properties;p1colour/p2properties;p2colour) 


(food1x,food1y,food1type/food2x,food2y,food2type|p1x(blob1),p1y(blob1),p1mass(blob1):p1x(blob2),p1y(blob2),p1mass(blob2);p1colour/p2x,p2y,p2mass;p2colour)   

|   food1    |    food2    |p1 prop. (blob1)|p1 prop. (blob2)|    p2 prop.   |   

Example:   
("x,y,m(0 or 1)/x,y,m(0 or 1)|x,y,m:x,y,m;r,g,b/x,y,m;r,g,b")
("200,400,0/100,350,1|300,245,50:250,245,40;255,255,255/600,150,200;255,255,255")
 
###Client

(eaten food coords(cord_x,cord_y,mass(1 or 0))|player properties(cord_x,cord_y,mass)|player clr(red,green,blue)|)
 
Example:   
("x,y,m(0 or 1)/x,y,m(0 or 1)|x,y,m:x,y,m|r,g,b")
("200,400,0/100,350,1|300,245,50:600,150,200|255,255,255")


###Game Data Structure

Food properties = 2d nested list
encoded: "x,y,m/x,y,m|x,y,m:x,y,m|r,g,b"
decoded: [[[x,y,m],[x,y,m],(r,g,b)],[[x,y,m],[x,y,m],(r,g,b)]]


[[x,y,m],[x,y,m]]
[[[x,y,m],[x,y,m],(r,g,b)],[[x,y,m],[x,y,m],(r,g,b)]]