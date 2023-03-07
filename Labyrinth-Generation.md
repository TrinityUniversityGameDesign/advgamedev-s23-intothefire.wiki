[[Home]]


### Overall Labyrinth Generation
Labyrinths generate in an N by N grid of uniform size. Each edge of the labyrinth contains a start room that is in the same position on each side (i.e. 4 rooms from the leftmost corner). Players begin here, and are offered 3 doors to proceed towards in. In each subsequent room, players should be offered 3 pathways to continue. 

TODO There should be pathways throughout the labyrinth that allow for traversal without going through a room. 

[Good Example of Explorable Rooms](https://youtu.be/alf-GIgWrR0?t=155)

### Labyrinth Events
Labyrinth events are periodic events that take place on a global scale, impacting the gameplay of each player. They should be accomplishable by every player regardless of stage, and should take about 30 seconds to complete. 
Examples of some events that could take place
* Mini-Boss event room
   * Teleports players to individual rooms where they must complete a DPS challenge to kill a mini-boss the fastest, gaining rewards based on their completion. 


### [[Trial Rooms]]
## Specification
Trial rooms have a number of factors that are consistent throughout the trial rooms. Difficulty increases as players delve towards the center of the labyrinth. Trial rooms lock upon entering, forbidding other players from entering until it is completed. Once a trial is completed, no other player can access that room. 
