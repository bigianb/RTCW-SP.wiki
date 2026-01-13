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

### entities

Every .bsp file has an entity called worldspawn which contains general level properties.

## escape1.ai and escape1.script

The script and ai files are very similar - I'm not really sure what the difference is other than convention.
The ai file contains item specific logic for actual entities in the level. The script file contains more generic logic
where the objects are not real entities in the level (for example there is a dummy object).
When the player clicks the yellow arrow to start the level, the g_playerStart cvar is set and this in turn calls the `playerstart` function of the `player` entry in the ai file.

That looks as follows:

    playerstart
    {
        mu_fade 0 1500
        mu_queue sound/music/c_military
        trigger dummy cinematic1
        trigger player cam1
    }

What this does is fade down the music and queue up some military music after the fade ends.
It then calls the cinematic1 script of the dummy object and then the cam1 script of the player object.

Once the cinematic have played, 2 entities nazi1 and nazi2 are spawned and the player is given the knife...

	trigger cine1_cleanup
	{
		trigger cine_door fast_up
		alertentity kill_c_nazi1
		alertentity kill_c_nazi2
		alertentity kill_cine1
		wait 5
		alertentity nazi1
		wait 5
		alertentity nazi2
		alertentity spawngun
		trigger player fix_bitset0
		trigger spawner dlight1off
		trigger spawner dlight2off
	}

	trigger fix_bitset0
	{
		accum 0 bitset 0 // post cutscene cell door should only trigger once
		giveweapon weapon_knife
		selectweapon weapon_knife
	}

nazi1 is the doctor. 