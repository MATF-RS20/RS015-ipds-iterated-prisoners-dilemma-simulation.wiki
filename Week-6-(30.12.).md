DONE
- tried fixing the bug when drawing specimen (radius increased for unknown reason after some unrelated changes), not sure if some underlying issue caused later problems or not, and a bug with random gaps between specimen persisted (later discovered new Specimen weren't being added to QGraphicScene)
- implemented logic behind logging info to stateHistory
- implemented playRound for Simulation (resolving conflict between specimen who want the same food)
- changed food slider to not start at 0 because it was causing SEGFAULT in food picking
- implemented slot to call one iteration of simulation (one round) every second
- implemented timer which calls advance for MainWindow at 60fps