## MVP Requirements
* have a grid / field (done)
* be able to create a chart (done)
* point/click to add performers (done)
* performers are draggable (done)

## At a minimum this project must be able to (beyond the MVP):
* view an animation of the moves from chart to chart
* print charts (save to pdf)

### To-Do
* Make sure migration from dev to prod doesn't delete/purge the DB
* Update first count of chart to match the position of last count on previous chart

### Done
* add multiple performers at a time following some form of specified or drawn path  
  * Add multiple in shape of rectangle block
  * Add multiple in shape of circle
* move groups of performers at a time by applying standard marching moves
* move groups of performers at a time in relation to a point(s)
* edit performer indicator labels (different letters for different instruments)
  * Can be set on performer insert
* switch between HS and College fields (as the hashes are placed differently between the two)
* save the state of the drill to a database to allow for future edits
* load a drill from a database to allow for edits

## Features that are outside of the scope of this project:
* collision detection of performers moving between charts
* audio overlay that pairs the song(s) with the drill