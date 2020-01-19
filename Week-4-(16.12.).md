DONE:
- refactored MainWindow to avoid double deallocation, memleak, constructor throwing exceptions, and other nasty things (there are still some bugs related to this left)
- refactored code and followed through naming convention that we initially agreed on
- created a huge functional up to date UML
- added additional methods for reseting food info and getters  
- started creating unit tests on separate branch and merged it later 
- changed vector of foods to vector of pointers to foods because of cases when there's more specimen than food (so we can assign nullptr to specimen)
- implemented logic around specimen remembering their meals
- added valid coordinates to specimen
- added advance method for refreshing scene

**Valid UML:**

![](https://i.imgur.com/Hy75fHh.png)

NEXT WEEK PLAN:
- add graphical components to food
- improve UI
- add some sort of help system
- fool-proof the statehistory class
- fix bugs in program logic
- link up the simulation with both food and specimen