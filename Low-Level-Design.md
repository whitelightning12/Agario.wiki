### Client Classes

* Blob
* Player (Inherits Blob) 
* Receiving (Ran in separate thread) 
* Send (Ran in separate thread) 

### Server Classes

* Receiving (Ran in separate thread) 
* Send (Ran in separate thread)

###Data Structures(from server)
(food coords(cord_x,cord_y, mass(1 or 0))|All player properties(cord_x,cord_y,mass)|all player clr(red,green,blue)|) [[[x,y,5],[x,y,5]],[[x,y,5],[x,y,5]]]

###Data Structure(from client)
(eaten food coords(cord_x,cord_y,mass(1 or 0))|player properties(cord_x,cord_y,mass)|player clr(red,green,blue)|) [[[x,y,5],[x,y,5]],[[x,y,5],[x,y,5]]]