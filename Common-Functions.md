##### Common Functions
* [dzn_fnc_getValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getvaluebykey)
* [dzn_fnc_setValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_setvaluebykey)
* [dzn_fnc_assignInVehicle](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_assigninvehicle)
* [dzn_fnc_getMissionParametes](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getmissionparametes)
* [dzn_fnc_getPosOnGivenDir](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getposongivendir)
* [dzn_fnc_isCombatCrewAlive](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_iscombatcrewalive)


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