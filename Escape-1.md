This is the first real level. It starts with a couple of cut scenes and then drops you into the cell with an open door.

## Files

The following files are used in the level:

* escape1.ai
* escape1.script
* escape1.bsp

## escape1.bsp

The BSP file is named after a Binary Space Partition tree - but it contains more than that.
The BSP is a structure which represents a 3d area as a binary tree where each node splits the space on a plane. It allows for fast collision detection between vectors and boxes which the engine does a lot of. This BSP is called the ClipMap in the code - I guess because it is used to clip vectors to geometry.

The bsp file also contains a list of objects called entities. Entities have a class name, a position and a collection of key / value pairs.