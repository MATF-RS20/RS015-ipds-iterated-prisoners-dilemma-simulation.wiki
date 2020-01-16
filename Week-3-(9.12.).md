DONE:

- made new branch graphicSim which implements a different approach to handling graphic representations of specimen
- downloaded and imported qcustomplot library to project
- developed class that will be used as graphics controllers in the future
- added plot widget to GUI and linked all components to their respective parameters
- added visual representation of specimen
- added painter function for specimen which also determines its starting position
- merged graphicSim branch with master, resolved all merge conflicts
- added respective images in different orientations and colors of chicks (the colors represent different strategies)
- added statehistory class which will be used for graphing of individual specimen histories
- implemented play/stop button features 
- added food class which will be used for determining how many specimen are interested in eating said food
 - implemented basic methods for food class, sorting by id, getters etc.
- added initializer for random positions for food (used in 2 classes, will later be boiled down to 1)
- implemented orientation and color of specimen depending on their orientation and strategy
- made it so all chicks are centered at all times, scaled all of them down
- had a nervous breakdown because we realized we don't have the same version of qt 
- had a second nervous breakdown because of Catch

**UML:**

![](https://i.imgur.com/REIlsYm.png)

**Early specimen representation:**

![Imgur1](https://i.imgur.com/Wtt1Ket.jpg)

**Chickens:**

![](https://i.imgur.com/D7Mm9Kr.png)

**Finalized specimen representation:**

![](https://i.imgur.com/SQlIAhp.jpg)
![](https://i.imgur.com/7jVkIrK.jpg)

**Darinka having a nervous breakdown while testing colorized:**

![Imgur3](https://i.imgur.com/cK9O4eD.jpg)

**Darinka having a second nervous breakdown while testing colorized:**

![Imgur4](https://i.imgur.com/33LlHUT.jpg)

**Encountered a weird bug where the built-in library worked for 1 out of 3 team members. We never managed to fix it, so we agreed on not using it:**

![](https://i.imgur.com/I2gXS2J.jpg)

**We also learned that it's a bad idea to set positions according to objects' IDs......that are implemented to grow with each new specimen on the field. And there were many, many specimen born and dead in each round or when creating new simulation with different parameters. What was happening:**

![](https://i.imgur.com/0QGJVyB.gif)

NEXT WEEK PLAN:
- implement specimen memory
- implement basic unit testing
- further develop food class
- start implementing graph visualization
- implement specimen movement, either by teleportation or linear
- link up the rest of the GUI with the main program
