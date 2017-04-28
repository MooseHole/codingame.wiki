# Coders of the Caribbean
[Contest](https://www.codingame.com/contests/coders-of-the-caribbean)  
[Source code](https://github.com/MooseHole/codingame/blob/master/Contests/CodersOfTheCaribbean.cpp)

## Main
* Each round
  * Update entities
    * Read from referee
    * Update Mine destruction time from Cannonballs
    * Remove Entities that were not updated
  * Determine possible movement targets for my ships
    * Closest Barrel if any Barrels exist and are unclaimed by my other Ships
    * If my Ship with the most rum (Honey) has more rum than the enemy Ship with the most rum (Whale)
      * Honey should take evasive actions
      * My other ships should target the enemy ship with the least rum (Blood)
    * If Honey has less rum than Whale
      * All ships should target Whale
  * Project the best path to each Ship's target
  * Run simulations with each permutation of Moves for my Ships using:
    * `pathMove` Follow the Ship's path, and afterward use `evadeMove`, which sets Speed to 2 and turns at random
    * WAIT
    * `shootMove` Shoot Cannonball at closest Ship, or aim at the vertical center of the map
    * `defaultMove` Drop Mine if it will hit a following enemy Ship, or shoot Cannonball at the closest Ship, or move at speed 1
  * Find the Grid that simulated the best scoring simulation
  * Output the trialMoves from that Grid

## Classes
###  Location
 A hexagon on the grid.  
`int x, y`
### Move
`int entityId` The id of the Ship that is doing the action.  
`string action` The action (PORT, FASTER, FIRE, etc.).  
`Location target` The target of a FIRE action.  
`string comment` The comment to display when executing this move.  
### Entity
Base class used for the elements in the game  
`int id` A unique identifier supplied by the referee or the simulation.  
`Location location` The location of this Entity.  
`bool updated` If false after all updates from the referee, this Entity should be removed.  
`string type` MINE, CANNONBALL, BARREL, or SHIP.  Used for identifying the child class' type.  
`int arg1, arg2, arg3, arg4` The default arguments supplied by the referee for each Entity.  
### Mine : Entity
`int timeToDestruction` Number of turns until a Cannonball hits this mine.  
`bool blocker` Not used.  
### Cannonball : Entity
`int firedFrom` The id of the Ship that fired this Cannonball.  Same as arg1.  Should have used getter/setter.  
`int turnsBeforeImpact` The number of turns before this Cannonball hits its target.  Same as arg2.  Should have used getter/setter.  
### Barrel : Entity
`int rum` The amount of rum in this barrel.  Same as arg1.  Should have used getter/setter.  
### Ship : Entity
`int turnsUntilCannon` The number of turns before a new Cannonball can be produced.  
`int turnsUntilMine` The number of turns before a new Mine can be produced.  
`int order` The order in which this ship outputs its Move.  Only used for friendly Ships.  
`int barrelsCollected` The amount of Barrels this Ship has collected in a simulation session.  
`int rumCollected` The amount of rum this Ship has collected in a simulation session.  
`Location tempLocation` The potential location of this Ship while detecting collisions.  
`Location tempBow` The potential location of the bow of this Ship while detecting collisions.  
`Location tempStern` The potential location of the stern of this Ship while detecting collisions.  
`int tempHeading` The potential heading of this Ship while detecting collisions.  
`bool collisionDetected` True if a collision was detected.  When true, do not update real values to temp values, and set the speed to 0.  
`map<int, string> path` The generated path to a selected target.  map<Turn, Move>.  
`bool usingPath` True if the Ship should be simulated as following its path.  
### ShipPather
A lightweight version of `Ship` used for determining a Ship's path.  Each object is a Ship's projected state on the Grid.  
`int heading` The current direction this is facing, 0-5.  
`int speed` The current speed, 0-2.  
`Location location` The current location.  
`string previousMove` The Move this state came from.  Used for rebuilding the path.  
`int turnNumber` The turn number.  
### Grid
Keeps track of everything.  Copies are made in which simulations are run.  Those simulations are scored and the best one is chosen for the final output.  
`map<int, Entity*> entities` All of the Entities.  Should have probably made separate containers for each of the 4 types.  
`int totalScore` Used in simulations to figure out which simulation run is best.  
`vector<Move> trialMoves` The proposed moves to output.  These will be projected to other moves in simulation.  

## Scoring Features
Win  `1000000`  
Lose  `-1000000`  
Each of my ships alive `1000`  
Each of my rum `100`  
Rum on Honey `1000`  
On edge `0 //-1`  
On hard edge `0 //-3`  
Each enemy ship alive `0 //-1`  
Each enemy rum `-10`  
1 hex between my ships `-100`  
2 hexes between my ships `-5`  
Each hex beyond 5 between my ships `-6`  
Each of my ship heading differences `0`  
Distance from closest barrel `-10`  
Each of my ships at speed 0 `-1`  
Each remaining barrel `0`  
Each hex away from Blood `-10`  
Each rum collected this run `10`  