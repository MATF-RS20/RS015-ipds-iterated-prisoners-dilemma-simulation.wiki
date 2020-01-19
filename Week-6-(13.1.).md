DONE
- tried fixing the bug when drawing specimen (radius increased for unknown reason after some unrelated changes), not sure if some underlying issue caused later problems or not, and a bug with random gaps between specimen persisted (later discovered new Specimen weren't being added to QGraphicScene)
- added so that specimen now stay in place if they don't get assigned food
- fixed major bug where food wasn't showing up, later discovered it was due to the food itself not being well initialized due to faulty assign operator
- added functionality to UI
- added help button as well as a help document that pops up when clicked
- added live graph plotting and general functionality to the graph
- fixed so that graph shows sum of all specimen in segments, not individual strategy population sizes
- drastically optimized the whole simulation, later discovered it was due to the .png that was the graphics representation of the food being too big (2K), and qt does not cache the scaled picture...
- implemented logic behind logging info to stateHistory
- implemented playRound for Simulation (resolving conflict between specimen who want the same food)
- changed food slider to not start at 0 because it was causing SEGFAULT in food picking
- implemented slot to call one iteration of simulation (one round) every second
- implemented timer which calls advance for MainWindow at 60fps
- added a lot of documentation
- minor bug fixes
- adjusted reproduction logic for a more balanced Dove-Hawk equilibrium
- added final touches to documentation

The moment we realized the .png just **might** be too big:

![](https://i.imgur.com/gXMWyn2.jpg)

Testing out a faulty version of the graph:

![](https://i.imgur.com/hW6VL24.jpg)

Dealing with runaway chickens bug:

![](https://i.imgur.com/YRNcOFf.jpg)



