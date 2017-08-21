* dirty rectangles
* pathfnding
* objects clusters (?)
* layers (terrain - objects - ui), layer manager

# Scenes

* start
* playing
* game over

Maybe:
* how to play
* pause/view statistics

# Tilemap

Projection: orthogonal  
Tiles: 40x40

Use shadows to make it look less flat (http://gamedevwithoutacause.com/?p=495) - maybe can program dynamic shadows?

Seamless tiles tool https://www.imgonline.com.ua/eng/make-seamless-texture.php

Bitmasking https://gamedevelopment.tutsplus.com/tutorials/how-to-use-tile-bitmasking-to-auto-tile-your-level-layouts--cms-25673

Use dirty rectangles technique

Что бы не плодились лишние тайлы обычно используют «переходный тип земли». То есть что бы свести вместе «землю», «воду» и «камень» не рисуют переходные типы «земля-вода», «земля-камень» и «камень-вода», которые при добавлении какой-нибудь «пустыни» тут же должны быть дополнены целым рядом новых тайлов, а считают, что все эти типы стыкуются через некий промежуточный тип земли, и тогда достаточно иметь наборы «земля-переходный тип», «камень-переходный тип» и «вода-переходный тип», и так далее. Такой подход совершенно точно используется в WarCraft II или Heroes of Might & Magic 2 (c)

***

# Pathfinding

Manhattan distance, 4 possible moves from one tile (north, south, east, west) - use for heuristics  
Euclidian distance   

One source - one destination; All sorce - one destination

A*, Greedy best fit search, Breadth first search, Dijkstra's

[Video about A*](https://www.youtube.com/watch?v=S4yQYiAECnM&t=34m50s)

> For the typical tower defence maze, entry and exit points are placed at the edge of the field, this means that Dijkstra won't as otherwise waste time by searching a big field in the wrong direction. In conjunction with the maze this means that Dijkstra and A* will search almost the same number of nodes, thus Dijkstra takes the win in this case for being faster per node. ([from here](https://gamedev.stackexchange.com/questions/12826/best-pathfinding-algorithm-for-a-tower-defense-game))

> In Tower Defense games, Jump Point Search and A* find the paths for one enemy at a time. Breadth First Search and Dijkstra's Algorithm find the paths for one map at a time. If you have 1000 enemies on 1 map, Jump Point Search or A* would run 1000 times. Breadth First Search or Dijkstra's Algorithm would run just 1 time. ([from here](https://www.reddit.com/r/programming/comments/2oh4sk/pathfinding_for_tower_defense_from_red_blob_games/))

### Pseudo

search for path  
if no path: search for destructable object with least hitpoints  
if several destructables with same hitpoints: search for closest  

***

# Objects
Sprites for some objects (expl., trees) may be drawn already with shadows beneath them

### Objects sketch
* entity (type; hitpoints)
* worldObj (zone) inherits from entity (type; hitpoints)
* templeObj (destroyable/creatable; loot/materials) inherits from entity (type; hitpoints)
* usables (food, meds, etc)