* dirty rectangles
* pathfnding
* objects clusters (?)
* layers (terrain - objects - ui), layer manager

# Tilemap

Projection: orthogonal
Tiles: 40x40

Use shadows to make it look less flat (http://gamedevwithoutacause.com/?p=495) - maybe can program dynamic shadows?

Use dirty rectangles technique

# Objects
Sprites for some objects (expl., trees) may be drawn already with shadows beneath them

# Objects sketch
* entity (type; hitpoints)
* worldObj (zone) inherits from entity (type; hitpoints)
* templeObj (destroyable/creatable; loot/materials) inherits from entity (type; hitpoints)
* usables (food, meds, etc)