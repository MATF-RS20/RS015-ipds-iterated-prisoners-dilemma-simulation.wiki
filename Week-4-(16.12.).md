DONE:
- added stateHistory class that keeps data on previous simulation states that we'll need for real time plotting
- minor additions to specimen constructor regarding their color, still in TODO
- added .pro file to .gitignore since it's been causing issues
- tweaking of graphicSim class
- close to final graphics interface and specimen representation placeholder
- added QCustomPlot library for plotting
- added raw Food class
- resolved errors concerning qt signals and slots
- added copy constructor, operator = to simulation and stateHistory
- added stateHistory getter that gets by strategy
- centered all specimen positions
- replaced the specimen placeholder shapes to real chicken photos
- lots of refactoring 
- implemented play and stop for simulation 
- added initial version of plotting method and separated plot colors into a method
- changed unnecessary ints to unsigneds
- added field for active foods in food class, fixed it to use shared_ptr and added food clearing
- implemented random number generator in range 
- implemented random assigning food to specimen and huge inner logic
- implemented sorting foods by id
- added different colors to chicks according to their type (strategy), centered and scaled the chicks down
- refactored MainWindow to avoid double deallocation, memleak, constructor throwing exceptions, and other nasty things (there are still some bugs related to this left)
- refactored code and followed through naming convention that we initially agreed on

**Chickens:**

![](https://i.imgur.com/D7Mm9Kr.png)

**Encountered a weird bug where the built-in library worked for 1 out of 3 team members. We never managed to fix it, so we agreed on not using it:**

![](https://i.imgur.com/I2gXS2J.jpg)

**Some additional progress on UI during that week:**

![](https://i.imgur.com/SQlIAhp.jpg)
![](https://i.imgur.com/7jVkIrK.jpg)

**We also learned that it's a bad idea to set positions according to objects' IDs......that are implemented to grow with each new specimen on the field. And there were many, many specimen born and dead in each round or when creating new simulation with different parameters. What was happening:**

![](https://i.imgur.com/jhVKWBy.jpg)
![](https://i.imgur.com/kVvpOaU.jpg)

