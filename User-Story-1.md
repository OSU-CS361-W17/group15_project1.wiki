As a player I want a ship placement function so that I can place my ships where I want them.

Conversation:  
* The player can select a location and orientation for each ship.  
* The player must select a valid location.  
 * Each ship can placed once and only once.  
 * No ship can be placed in such a way that it goes beyond the boundary.  
 * Ships cannot be placed in the same.  
* When the player clicks "place" the ship is placed.  

Confirmation:    
1. Select Ship:Aircraft Carrier Row:1 Column:5 Orientation:vertical and click Place  
   * The Aircraft Carrier is placed correctly.  
2. Select Ship:Aircraft Carrier Row:5 Column:1 Orientation:horizontal and click Place  
   * The Aircraft Carrier is not moved.  
3. Select Ship:Submarine Row:5 Column:1 Orientation:horizontal and click Place  
   * The Submarine is placed in the correct location.  
4. Select Ship:Cruiser Row:1 Column:5 Orientation:horizontal and click Place  
   * The Cruiser is not placed and an error message is displayed.  
5. Select Ship:Cruiser Row:1 Column:3 Orientation:horizontal and click Place  
   * The Cruiser is not placed and an error message is displayed.  
6. Select Ship:Cruiser Row:1 Column:3 Orientation:vertical and click Place  
   * The Cruiser is placed correctly.  
7. Select Ship:Battleship Row:7 Column:2 Orientation:horizontal and click Place  
   * The Battleship is placed correctly.  
8. Select Ship:Destroyer Row:1 Column:10 Orientation:horizontal and click Place  
   * The Destroyer is not placed and an error message is displayed.  
9. Select Ship:Destroyer Row:10 Column:10 Orientation:vertical and click Place  
   * The Destroyer is not placed and an error message is displayed.  
10. Select Ship:Destroyer Row:1 Column:9 Orientation:vertical and click Place  
   * The Destroyer is placed correctly.  




