##### Area Functions
* [dzn_fnc_assignInBuilding](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_assigninbuilding)
* [dzn_fnc_convertTriggerToLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_converttriggertolocation)
* [dzn_fnc_createPathFromKeypoints](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_createpathfromkeypoints)
* [dzn_fnc_createPathFromRandom](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_createpathfromrandom)
* [dzn_fnc_getHousePositions](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_gethousepositions)
* [dzn_fnc_getHousesNear](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_gethousesnear)
* [dzn_fnc_getRandomPointInZone](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getrandompointinzone)
* [dzn_fnc_getZonePosition](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_getzoneposition)
* [dzn_fnc_isInLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isinlocation)
* [dzn_fnc_isInWater](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_isinwater)
* [dzn_fnc_ccUnits](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_ccunits)
* [dzn_fnc_ccPlayers](https://github.com/10Dozen/dzn_commonFunctions/wiki/Area-Functions#dzn_fnc_ccplayers)

***

#### Area Functions

##### dzn_fnc_assignInBuilding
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

##### dzn_fnc_convertTriggerToLocation
`@Location = [@Trigger, @Delete trigger?] call dzn_fnc_convertTriggerToLocation`
<br /><br />`INPUT:`
<br />`0 (Trigger)		- reference trigger`
<br />`1 (BOOL)		- delete trigger?`
<br />`OUTPUT: Location`
<br /><br />Convert given trigger to location of same size/shape.

##### dzn_fnc_createPathFromKeypoints
`[@Group, @Array of keypoints, (@Number of points)] call dzn_fnc_createPathFromKeypoints`
<br /><br />`INPUT:`
<br />`0: GROUP		- Group which will get waypoints`
<br />`1: ARRAY		- Keypoints`
<br />`2: NUMBER (Optional)	- Number of how many waypoits should be created from keypoints`
<br />`OUTPUT: NULL`
<br /><br />Creates waypoints throu 3 to 6 randomly chosen keypoints. Last will cycle.

##### dzn_fnc_createPathFromRandom
`[@Group, @Array of locations, (@Number of points)] spawn dzn_fnc_createPathFromRandom`
<br /><br />`INPUT:`
<br />`0: GROUP		- Group which will get waypoints`
<br />`1: ARRAY		- Array of locations`
<br />`2: NUMBER (Optional) 	- Number of how many waypoits should be created from keypoints`
<br />`OUTPUT: NULL`
<br /><br />Creates waypoints throu 3 to 6 randomly chosen points inside area. Last will cycle.

##### dzn_fnc_getHousePositions
`@List of PositionIDs = @Building call dzn_fnc_getHousePositions`
<br /><br />`INPUT:`
<br />`0: OBJECT	- House to be checked`
<br />`OUTPUT: ARRAY (list of position ids)`
<br /><br />Return number of building positions

##### dzn_fnc_getHousesNear
`@List of buildings = [@Pos, @Distance, (@List of allowed houses), (@List of not allowed houses)] call dzn_fnc_getHousesNear`
<br /><br />`INPUT:`
<br />`0: POS3D			- Position to search around`
<br />`1: NUMBER			- Distance in meters to search`
<br />`2: ARRAY	(Optional)	- List of classnames to search (if nil - "House" will be checked)`
<br />`3: ARRAY	(Optional)	- List of classnames to exclude `
<br />`OUTPUT: ARRAY (list of houses)`
<br /><br />Return list of structures with 'buildingPos'es	

##### dzn_fnc_getRandomPointInZone
`@Pos = @Array of locations call dzn_fnc_getRandomPointInZone`
<br /><br />`INPUT:`
<br />`0: ARRAY	- locations to find`
<br />`OUTPUT:	ARRAY Pos3d`
<br /><br />Return random position inside given location or locations

##### dzn_fnc_getZonePosition
`@Array of Zone positioning = (@Array of locations) call dzn_fnc_getZonePosition`
<br /><br />`INPUT:`
<br />`0 (ARRAY)- array of locations`
<br />`OUTPUT:ARRAY (Pos3d, xMin, yMin, xMax, yMax)`
<br /><br />Return central position of locations and max and min of x and y

##### dzn_fnc_isInLocation
`@In location? = [@Pos, @Array of locations] call dzn_fnc_isInLocation`
<br /><br />`INPUT:`
<br />`0: POS3d	- Position to check`
<br />`1: ARRAY	- Array of locations to check`
<br />`OUTPUT:	BOOLEAN`
<br /><br />Return is position is in any of given location

##### dzn_fnc_isInWater
`@In water? = @Pos call dzn_fnc_isInWater`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Position to check`
<br />`OUTPUT: BOOLEAN`
<br /><br />Return TRUE if position is not on surface above sea level

##### dzn_fnc_ccUnits
`@Result = [@Conditions, @Operator, @Value] call dzn_fnc_ccUnits`
<br /><br />`INPUT:`
<br />`0: ARRAY	- array of conditions in format [@Trigger or @Array of triggers (OBJECT or ARRAY), @Side (SIDE), @Custom conditions (STRING)], where _x is the reference to units`
<br />`1: STRING	- Comparsion operator: "==", "!=", ">", ">=", "<", "<="  (if "" or not passed -- function will return list of the units that match conditions)`
<br />`2: NUMBER	-  Number to compare (if -1 or not passed -- function will return list of the units that match conditions)`
<br />`OUTPUT: BOOLEAN`
<br /><br />Count all units in given area (or from all map if list of triggers not passed) and compare with given value via operator. OR return list of the units which match conditions

##### dzn_fnc_ccPlayers
`@Result = [@Conditions, @Operator, @Value] call dzn_fnc_ccPlayers`
<br /><br />`INPUT:`
<br />`0: ARRAY	- array of conditions in format [@Trigger or @Array of triggers (OBJECT or ARRAY), @Custom conditions (STRING)], where _x is the reference to units`
<br />`1: STRING	- Comparsion operator: "==", "!=", ">", ">=", "<", "<="  (if "" or not passed -- function will return list of the units that match conditions)`
<br />`2: NUMBER	- Number to compare (if -1 or not passed -- function will return list of the units that match conditions)`
<br />`OUTPUT: BOOLEAN`
<br /><br />Count all players in given area (or from all map if list of triggers not passed) and compare with given value via operator. OR return list of the units which match conditions