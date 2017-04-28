# Hypersonic
[Contest](https://www.codingame.com/contests/hypersonic)  
[Source code](https://github.com/MooseHole/codingame/blob/master/Contests/HyperSonic.cpp)

updateThreats:
	Cascade: Update bombs to the lowest amount of time left that will hit them
	Threaten: Update tiles to the time left of each bomb that will hit them
updateReachable:
	Populates distance from player map
	Populates collection of tiles that can be reached
	Sets tiles off limits where (distance from player) == (tile time left)
updateBlastScores:
	Populates score map, which is the number of boxes hit by bombs placed in that tile
updatePlayerMoves:
	Populates player's next steps (center, north, south, east, west) with possible commands

reachable tile sort:
	1. distance == 0 and blast score > 0
	2. distance == 1 and item
	3. tile isn't the lowest time left available (avoids getting trapped in dangerous aisles)
	4. distance < 8 and...
		a. highest blast score
		b. has item
	5. lowest distance
	6. highest blast score
	7. has item
	8. index of square (unique static number)
	
For each sorted destination, if the whole area will be flooded with a blast, move on to the next
evaluate these sorted destinations in these situations as necessary:
	1. Assume each enemy has placed a bomb in their current location, If I am at my destination, place a bomb.
	2. If I have placed a bomb, find the next destination so I can start moving to it.
	3. If there are no safe next moves, evaluate from the beginning as if nobody has placed a bomb.  This prevents me from standing still when I may be safe.

updateTargetDistance:
	Populates distance from target map

find next step with the lowest distance and move there
	

	
Not implemented:
	Check if enemy will be trapped if I place a bomb on current square