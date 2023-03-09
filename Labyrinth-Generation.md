[[Home]]


# Overall Labyrinth Generation
Labyrinths generate in an N by N grid of uniform size where N is odd. Each edge of the labyrinth contains a start room that is in the same position on each side (i.e. 4 rooms from the leftmost corner). Players begin here, and are offered 3 doors to proceed towards in. In each subsequent room, players should be offered 3 pathways to continue. Each room indicates whether they have been completed or not.

## Navigating the Labyrinth
Navigating the Labyrinth is done through Hallways. 

TODO 
* There should be pathways throughout the labyrinth that allow for traversal without going through a room. 
* Should players be allowed to complete rooms that have already been completed by another player?
* Should players be allowed to enter rooms that are currently being completed by another player?

[Good Example of Explorable Rooms](https://youtu.be/alf-GIgWrR0?t=155)

## Center Rooms
Upon completing the center room first, players unlock a Super-Smash-Bros-esque super room. 

## Labyrinth Events
Labyrinth events are periodic events that take place on a global scale, impacting the gameplay of each player. They should be accomplishable by every player regardless of stage, and should take about 30 seconds to complete. Some may be challenges against other players (asynchronously or not), independently completed events, etc. After a notification appears on screen, players should be teleported to a different space to complete all events, and awarded 3 seconds of immunity upon re-entering the labyrinth. Events can be Side (Taking 1-2 minutes) or Major (Happening over the whole game or 5 minutes) or Micro (10 seconds). Side events pause the game timer and teleport the players outside of the arena in some form or fashion. Micro and Major events happen concurrently with Labyrinth Exploration.


**Examples of some Micro Events that could take place**
* The Floor Is Lava
   * Lava begins to flood the labyrinth. Players must jump every 10 seconds or die. 
* Meteors
   * Spawn meteors from the sky to impact the labyrinth at random locations.
* Snow / Acid Piles
   * For snow, this would slow down movement over a particular area. Similar to snow, the acid will do damage per second exposed. -- Added By Larry
* Portal Gates in pathways 
   * This would be placed around the labyrinth and act as a pathway in a different part of the arena. Similar to Portal. -- Added by Larry

**Examples of some Side events that could take place**
* Mini-Boss Event Room
   * Teleports players to individual rooms where they must complete a DPS challenge to kill a mini-boss the fastest, gaining rewards based on their completion. 
* Team Hunt
   * Players are randomly assigned a partner and must race through a series of challenges to complete the event fastest. 
* Spleef
   * Players are in a room where the floor falls away over time and players must stay alive as long as they can.
* Skirmish
   * A smaller-scale final showdown.

**Examples of some Major events that could take place.**
* Scavenger Hunt
   * Retrieve objects by completing different types of rooms. Obtain all the items fastest to win the mini-game. 
* Traveling boss that drops loot upon dealing damage thresholds?

## Extra Labyrinth Points of Interest
* Shops in between labyrinth - items you can buy only affect the other players. (Needs some form of currency obtainable in the labyrinth, kill other players to get currency, sell augments to get currency)
* Traps -> Maneuver around them or experience a "death"
* Power-Up for health and buffs -- Added by Larry

## Trial Room Specification
[[Trial Rooms]] have a number of factors that are consistent throughout the trial rooms. Difficulty increases as players delve toward the center of the labyrinth. Trial rooms lock upon entering, forbidding other players from entering until it is completed. Once a trial is completed, no other player can access that room. 

Trial room's floor should be a quad of size 60 by 60. This makes them fit into the labyrinth. The interiors of the room can vary to create the illusion of size or lengthened hallways or open areas.
