##### Common Functions
* [dzn_fnc_getValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getvaluebykey)
* [dzn_fnc_setValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_setvaluebykey)

##### Area Functions

##### Base Functions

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

***
#### Base Functions

***
#### Environment Functions

***
#### Inventory Functions