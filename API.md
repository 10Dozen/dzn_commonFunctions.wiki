##### Common Functions
* [dzn_fnc_getValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getvaluebykey)
* [dzn_fnc_setValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_setvaluebykey)
* [dzn_fnc_assignInVehicle](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_assigninvehicle)
* [dzn_fnc_getMissionParametes](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getmissionparametes)
* [dzn_fnc_getPosOnGivenDir](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getposongivendir)
* [dzn_fnc_isCombatCrewAlive](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_iscombatcrewalive)


##### Area Functions
* [dzn_fnc_assignInBuilding](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_assigninbuilding)
* [dzn_fnc_convertTriggerToLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_converttriggertolocation)
* [dzn_fnc_createPathFromKeypoints](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_createpathfromkeypoints)
* [dzn_fnc_createPathFromRandom](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_createpathfromrandom)
* [dzn_fnc_getHousePositions](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_gethousepositions)
* [dzn_fnc_getHousesNear](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_gethousesnear)
* [dzn_fnc_getRandomPointInZone](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getrandompointinzone)
* [dzn_fnc_getZonePosition](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getzoneposition)
* [dzn_fnc_isInLocation](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_isinlocation)
* [dzn_fnc_isInWater](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_isinwater)


##### Base Functions
* [dzn_fnc_deployVehiclesAtBasepoint](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_deployvehiclesatbasepoint)

##### Environment Functions

##### Inventory Functions

***

#### Common Functions
##### dzn_fnc_getValueByKey
`@Value = [@Array, @Key] call dzn_fnc_getValueByKey`
<br /><br />`INPUT:`
<br />`0 (ARRAY)	- key-value array to search`
<br />`1 (STRING)	- key string to found`
<br />`OUTPUT: Value related to key (STRING, NUMBER or ARRAY)`
<br /><br />Return value by key from key-value array (e.g. ["Gunner", ["John", 25]] - return ["John", 25] by key "Gunner")

##### dzn_fnc_setValueByKey
`[@Array, @Key, @NewValue] call dzn_fnc_setValueByKey`
<br /><br />`INPUT:`
<br />`0 (ARRAY)- key-value array to update`
<br />`1 (STRING)- key string to update`
<br />`2 (STRING, NUMBER or ARRAY) - new value to be set`
<br />`OUTPUT: None`
<br /><br />Update key-value array with given value for given key.

##### dzn_fnc_assignInVehicle
`[@Unit, @Vehicle, @Role] call dzn_fnc_assignInVehicle`
<br /><br />`INPUT:`
<br />`0: OBJECT- unit `
<br />`1: OBJECT- vehicle to assign to`
<br />`2: STRING- role in vehicle: "driver", "gunner", "commander", "cargo", "turret1"`
<br />`OUTPUT:NULL`
<br /><br />Assign unit in given vehicle as given role.

##### dzn_fnc_getMissionParametes
`call dzn_fnc_getMissionParametes`
<br /><br />`OUTPUT: None`
<br /><br />Convert mission parameters classes to variables of the same name

##### dzn_fnc_getPosOnGivenDir
`[getPos player, 270, 1000] call dzn_fnc_getPosOnGivenDir`
<br /><br />`INPUT:`
<br />`0: Pos3d 		- StartPos`
<br />`1: Number 		- Direction from start pos`
<br />`2: Number		- Distance from start pos`
<br />`OUTPUT:	ARRAY Pos3d`
<br /><br />Return position on given direction and distance from base point

##### dzn_fnc_isCombatCrewAlive
`@IsAlive = @Vehicle call dzn_fnc_isCombatCrewAlive`
<br /><br />`INPUT:`
<br />`0: VEHICLE		- vehicle to check`
<br />`OUTPUT: BOOL`
<br /><br />Check if Gunner and Commander of vehicle are alive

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

***

#### Base Functions

##### dzn_fnc_deployVehiclesAtBasepoint
`@ListOfSpawned = [@GameLogic-Core, @Classname or @Array of classnames or @Considered array of classnames, @Randomize?] spawn dzn_fnc_deployVehiclesAtBasepoint`
<br /><br />`INPUT:`
<br />`0:  @GameLogic-Core (OBJECT	- gamelogic synchronized with other game logics, which are placeholders of vehicles to spawn.`
<br />`1:`
<br />`@Classname (STRING)				- classname of vehicle to spawn`
<br />`@Array of classnames (ARRAY of STRINGS) 	- classnames of vehicles to spawn (one by one)`
<br />`@Considered array of classnames (ARRAY of [@Classname, @Quantity])  - classnames and quantity of each classname should be spawned one by one`
<br />`2:  @Randomize? (BOOLEAN	- should we pick classnames one by one (false) or in random order (true)`
<br />`OUTPUT: @List of objects`
<br /><br />Spawn given units at positions of objects synchronized with core object. Direction of spawned objects is the direction of synchronized object.

***

#### Environment Functions

***

#### Inventory Functions