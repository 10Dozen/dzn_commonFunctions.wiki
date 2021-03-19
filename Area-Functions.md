* [dzn_fnc_assignInBuilding](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_assigninbuilding)
* [dzn_fnc_ccPlayers](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_ccplayers)
* [dzn_fnc_ccUnits](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_ccunits)
* [dzn_fnc_convertTriggerToLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_converttriggertolocation)
* [dzn_fnc_createPathFromKeypoints](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_createpathfromkeypoints)
* [dzn_fnc_createPathFromRandom](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_createpathfromrandom)
* [dzn_fnc_createPathFromRoads](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_createpathfromroads)
* [dzn_fnc_getHousePositions](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_gethousepositions)
* [dzn_fnc_getHousesNear](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_gethousesnear)
* [dzn_fnc_getLocationBuildings](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getlocationbuildings)
* [dzn_fnc_getLocationRoads](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getlocationroads)
* [dzn_fnc_getRandomPoint](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getrandompoint)
* [dzn_fnc_getRandomPointInZone](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getrandompointinzone)
* [dzn_fnc_getZonePosition](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getzoneposition)
* [dzn_fnc_isInArea2d](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isinarea2d)
* [dzn_fnc_isInLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isinlocation)
* [dzn_fnc_isInWater](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isinwater)
* [dzn_fnc_isPlayerInArea](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isplayerinarea)
* [dzn_fnc_isPlayerNear](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isplayernear)
* [dzn_fnc_selectRandomAsset](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_selectrandomasset)

***

#### dzn_fnc_assignInBuilding
`[@Unit, @List of Buildings, (@Positive Filter), (@Filter to exclued), (@Create WP?)] spawn dzn_fnc_assignInBuilding;`
<br /><br />`INPUT:`
<br />`0: UNIT			- Unit which will get position in building`
<br />`1: ARRAY			- List of zone's buildings`
<br />`2: ARRAY (Optional)	- List of classnames to find `
<br />`3: ARRAY (Optional)	- List of classnames to exlude`
<br />`4: BOOLEAN			- Is unit an object or unit (will create WP for unit)`
<br />`OUTPUT: NULL`
<br /><br />Select random building of given list, filter it (optional) and select position in building.
If @Create WP passed and true - waypoint will be created for unit to hold.
If no building with inner positons were found - don't move unit to any building (if no building near - do nothing).

***

#### dzn_fnc_ccPlayers
`@Result = [@Area, @CustomCondition, @OperatorAndValue] call dzn_fnc_ccPlayers`
<br /><br />`INPUT:`
<br />`0: TRIGGER or List of TRIGGERS or []	- area to search (1 or several triggers). If [] - all map units will be checked`
<br />`1: STRING	- custom conditions where _x is reference to unit ("" or nil if not used)`
<br />`2: STRING	- comparative operator and value (e.g. "> 4", "== 15")`
<br />`OUTPUT: OUTPUT: BOOLEAN or ARRAY`
<br /><br />Count all players in given area (or from all map if list of triggers not passed) and compare with given value via operator (returns boolean - result of the comparsion). OR returns list of the units which match conditions, if no comparative operator passed .
<br />`EXAMPLES:`
<br />    

    _isInTrigger = [ Trg1, "", "< 4"] call dzn_fnc_ccPlayers; // Returns True if there are less than 4 players in Trg1
    _armedPlayersPresent = [ [Trg1,Trg2,Trg3], "primaryWeapon _x != ''", "> 2"] call dzn_fnc_ccPlayers; // Returns True if there are at least 3 players with non-empty primary weapon in triggers
    _countAllMapPlayers = [ [], "", ""] call dzn_fnc_ccPlayers; // Returns list of all players on the map
    _list = [ [Trg1,Trg2,Trg3] ] call dzn_fnc_ccPlayers; // Returns list of players in given triggers

***

#### dzn_fnc_ccUnits
`@Result = [@Area, @Side, @CustomCondition, @OperatorAndValue] call dzn_fnc_ccUnits`
<br /><br />`INPUT:`
<br />`0: TRIGGER or List of TRIGGERS or []	- Area to search (1 or several triggers). If [] - all map units will be checked `
<br />`1: STRING	- side of units ("west","east","resistance")`
<br />`2: STRING	- custom conditions where _x is reference to unit ("" or nil if not used) undefined`
<br />`3: STRING	- comparative operator and value (e.g. "> 4", "== 15")`
<br />`OUTPUT: BOOLEAN or ARRAY`
<br /><br />Count all units in given area (or from all map if list of triggers not passed) and compare with given value with operator (returns boolean - result of the comparsion). OR return list of the units which match conditions if no comparative operator passed.
<br />`EXAMPLES:`
<br />    

    _areWestsHere = [ Trg1, "west", "", "< 4"] call dzn_fnc_ccUnits; // Returns True if there less than 4 units of the West side in Trg1
    _areArmedResistanceHerer = [ [Trg1,Trg2,Trg3], "resistance", "primaryWeapon _x != ''", "> 2"] call dzn_fnc_ccUnits; // Returns True if there are more than 2 resistance units with non-empty primary weapon
    _countAllMapUnits = [ [], "west", ""] call dzn_fnc_ccUnits; // Returns list of all West units on map
    _list = [ [Trg1,Trg2,Trg3], "east"] call dzn_fnc_ccUnits; // Returns list of all East units in given triggers


***

#### dzn_fnc_convertTriggerToLocation
`@Location = [@Trigger, @Delete trigger?] call dzn_fnc_convertTriggerToLocation`
<br /><br />`INPUT:`
<br />`0 (Trigger)		- reference trigger`
<br />`1 (BOOL)		- delete trigger?`
<br />`OUTPUT: Location`
<br /><br />Convert given trigger to location of same size/shape.

***

#### dzn_fnc_createPathFromKeypoints
`[@Group, @Array of keypoints, (@Number of points)] call dzn_fnc_createPathFromKeypoints`
<br /><br />`INPUT:`
<br />`0: GROUP		- Group which will get waypoints`
<br />`1: ARRAY		- Keypoints`
<br />`2: NUMBER (Optional)	- Number of how many waypoits should be created from keypoints`
<br />`OUTPUT: NULL`
<br /><br />Creates waypoints throu 3 to 6 randomly chosen keypoints. Last will cycle.

***

#### dzn_fnc_createPathFromRandom
`[@Group, @Array of locations/triggers, (@Number of points)] spawn dzn_fnc_createPathFromRandom`
<br /><br />`INPUT:`
<br />`0: GROUP		- Group which will get waypoints`
<br />`1: ARRAY		- Array of locations/triggers`
<br />`2: NUMBER (Optional) 	- Number of how many waypoits should be created from keypoints`
<br />`OUTPUT: NULL`
<br /><br />Creates waypoints throu 3 to 6 randomly chosen points inside area. Last will cycle.

***

#### dzn_fnc_createPathFromRoads
`[@Group, @Roads, (@Number of points), @Cycle?] call  dzn_fnc_createPathFromRoads`
<br /><br />`INPUT:`
<br />`0: GROUP	- Group which will get waypoints`
<br />`1: ARRAY	- Road objects`
<br />`2: NUMBER	- (Optional) Number of how many waypoits should be created from keypoints`
<br />`3: BOOL	- (Optional) Need to cycle path`
<br />`OUTPUT: NULL`
<br /><br />Creates waypoints throu 3 to 6 randomly chosen keypoints. Last will cycle.
***

#### dzn_fnc_getHousePositions
`@List of PositionIDs = @Building call dzn_fnc_getHousePositions`
<br /><br />`INPUT:`
<br />`0: OBJECT	- House to be checked`
<br />`OUTPUT: ARRAY (list of position ids)`
<br /><br />Return number of building positions

***

#### dzn_fnc_getHousesNear
`@List of buildings = [@Pos, @Distance, (@List of allowed houses), (@List of not allowed houses)] call dzn_fnc_getHousesNear`
<br /><br />`INPUT:`
<br />`0: POS3D			- Position to search around`
<br />`1: NUMBER			- Distance in meters to search`
<br />`2: ARRAY	(Optional)	- List of classnames to search (if nil - "House" will be checked)`
<br />`3: ARRAY	(Optional)	- List of classnames to exclude `
<br />`OUTPUT: ARRAY (list of houses)`
<br /><br />Return list of structures with 'buildingPos'es

***
	
#### dzn_fnc_getLocationBuildings
`@ZoneBuildings = [@ArrayOfLocations/Triggers, @PositiveFilter, @NegativeFilter] call dzn_fnc_getLocationBuildings`
<br /><br />`INPUT:`
<br />`0: ARRAY	- List of locations/triggers where to find houses`
<br />`1: ARRAY	- (optional) Positive filter (to return only items from the list)`
<br />`2: ARRAY	- (optional) Negative filter (to return items EXCEPT buildings from the list)`
<br />`OUTPUT: ARRAY (List of buildings)`
<br /><br />Return a list of buildings placed inside given locations

***

#### dzn_fnc_getLocationRoads
`@ZoneRoads = @ArrayOfLocations call dzn_fnc_getLocationRoads`
<br /><br />`INPUT:`
<br />`0: ARRAY	- List of locations/triggers to search in`
<br />`OUTPUT: ARRAY (List of road segments)`
<br /><br />Return a list of roads placed inside given locations

***

#### dzn_fnc_getRandomPoint
`@Pos3d = [@Pos3d, @Radius, @(optionalHeight] call dzn_fnc_getRandomPoint`
`@Pos3d = [@Trigger/Location, @Height] call dzn_fnc_getRandomPoint`
`@Pos3d = [ @List of Triggers/Locations, @Height] call dzn_fnc_getRandomPoint`
<br /><br />`INPUT:`
<br />`0: ARRAY or TRIGGER or LOCATION	- Pos3d array or List of Triggers/Locations or single Trigger/Location.`
<br />`1: NUMBER	- Radius and/or Maximum height`
<br />`OUTPUT: ARRAY (Pos3d)`
<br /><br />Return randomly selected Pos3d(ATL) if @Height is passed (if @Height is not passes - zero height is returned).
<br />`EXAMPLES:`
<br />    

    _pos1 = [Trg1, 50] call dzn_fnc_getRandomPoint;
    _pos2 = [[Trg2,Trg3,Trg4], 10] call dzn_fnc_getRandomPoint;
    _pos3 = [[1000,1000,0], 150, 150] call dzn_fnc_getRandomPoint;
    _posOnSurface = [Trg1] call dzn_fnc_getRandomPoint;

***

#### dzn_fnc_getRandomPointInZone
`@Pos = @Array of locations/triggers call dzn_fnc_getRandomPointInZone`
<br /><br />`INPUT:`
<br />`0: ARRAY	- locations/triggers to find in`
<br />`OUTPUT:	ARRAY Pos3d`
<br /><br />Return random position inside given location/trigger or locations/triggers

***

#### dzn_fnc_getZonePosition
`@Array of Zone positioning = (@Array of locations/triggers) call dzn_fnc_getZonePosition`
<br /><br />`INPUT:`
<br />`0 (ARRAY)- array of locations/triggers`
<br />`OUTPUT:ARRAY (Pos3d, xMin, yMin, xMax, yMax)`
<br /><br />Return central position of locations/triggers and max and min of x and y

***

#### dzn_fnc_isInArea2d
`@Boolean = [ @Object or @Pos3d to check, @Pos3d, @Distance ] call dzn_fnc_isInArea2d`
<br /><br />`INPUT:`
<br />`0: OBJECT or ARRAY(POS3D)	- object or position to check`
<br />`1: ARRAY(POS3D)	- position of area's center`
<br />`2: NUMBER	- radius of area in meters `
<br />`OUTPUT: BOOLEAN (true - in raduis, false - out of radius)`
<br /><br />Return True if given object or position is in given radius of given position.

***

#### dzn_fnc_isInLocation
`@In location? = [@Pos, @Array of locations/triggers] call dzn_fnc_isInLocation`
<br /><br />`INPUT:`
<br />`0: POS3d	- Position to check`
<br />`1: ARRAY	- Array of locations/triggers to check`
<br />`OUTPUT:	BOOLEAN`
<br /><br />Return is position is in any of given locations/triggers

***

#### dzn_fnc_isInWater
`@In water? = @Pos call dzn_fnc_isInWater`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Position to check`
<br />`OUTPUT: BOOLEAN`
<br /><br />Return TRUE if position is not on surface above sea level

***

#### dzn_fnc_isPlayerInArea
`@Boolean = [@Area, (@Mode)] call dzn_fnc_isPlayerInArea`
<br /><br />`INPUT:`
<br />`0: TRIGGER or LOCATION	- trigger or location to check`
<br />`1: STRING	- (optional) mode of return value ("bool" or "player")`
<br />`OUTPUT: BOOLEAN (true - if there are players near) or OBJECT (player)`
<br /><br />Return True if any player is in given area (location or trigger)

***

#### dzn_fnc_isPlayerNear
`@Boolean = [@Obejct/@Pos3d, (@Distance), (@Mode)] call dzn_fnc_isPlayerNear`
<br /><br />`INPUT:`
<br />`0: OBJECT or ARRAY	- position to check, object or pos3d`
<br />`1: NUMBER	- (optional) distance from position to check, 1000 by default`
<br />`2: STRING	- (optional) mode ("bool" or "player")`
<br />`OUTPUT: BOOLEAN (true - if there are players near) or OBJECT (player) `
<br /><br />Return True if any player is in given distance of given position or object

***

#### dzn_fnc_selectRandomAsset
`@Asset = [@Logic, @Type] call dzn_fnc_selectRandomAsset`
<br /><br />`INPUT:`
<br />`0: GAME LOGIC or ARRAY	- Game logic synced with 'asset game logics'/triggers or Array of 'asset game logics'/triggers`
<br />`1: STRING	- Type of removing unselected assets: "None"(default) - do not remove; "All" - remove both objects and markers (for trigger-based assets); "Objects" - remove only objects; "Markers" - remove obly markers (for trigger-based assets);`
<br />`OUTPUT: @OBJECT (Asset)`
<br /><br />Selects single asset (bunch of objects synced with single GameLogic or placed inside trigger) from list of synced assets (assets synced to core item or from array), then removes other assets if not needed.
<br />`EXAMPLES:`
<br />    

    // Selects synced asset and remove all other asset objects/markers. "randomAssetLogic" is a game logic synced with (triggers covering asset objects) or (game logics synced with asset objects)
    _asset = [randomAssetLogic, "All"] call dzn_fnc_selectRandomAsset;

    // Selects asset from array of triggers and remove markers from all other assets
    _asset2 = [[Trg1, Trg2], "Markers"] call dzn_fnc_selectRandomAsset