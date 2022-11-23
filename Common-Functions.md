
* [dzn_fnc_addAction](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_addaction)
* [dzn_fnc_assignInVehicle](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_assigninvehicle)
* [dzn_fnc_createVehicle](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_createvehicle)
* [dzn_fnc_createVehicleCrew](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_createvehiclecrew)
* [dzn_fnc_getByPath](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_getbypath)
* [dzn_fnc_getComposition](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_getcomposition)
* [dzn_fnc_getMissionParametes](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_getmissionparametes)
* [dzn_fnc_getPosOnGivenDir](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_getposongivendir)
* [dzn_fnc_getValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_getvaluebykey)
* [dzn_fnc_inString](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_instring)
* [dzn_fnc_isCombatCrewAlive](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_iscombatcrewalive)
* [dzn_fnc_parseSFML](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_parseSFML)
* [dzn_fnc_playAnimLoop](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_playanimloop)
* [dzn_fnc_selectAndRemove](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_selectandremove)
* [dzn_fnc_setByPath](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_setByPath)
* [dzn_fnc_setComposition](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_setcomposition)
* [dzn_fnc_setValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_setvaluebykey)
* [dzn_fnc_setVars](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_setvars)
* [dzn_fnc_setVelocityDirAndUp](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_setvelocitydirandup)
* [dzn_fnc_stringify](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_stringify)
* [dzn_fnc_report](https://github.com/10Dozen/dzn_commonFunctions/wiki/Common-Functions#dzn_fnc_report)



***

#### dzn_fnc_addAction
`@ActionId = [ @Object, @Name, @Code, (@Radius, @Condition, @Priority) ] call dzn_fnc_addAction`
<br /><br />`INPUT:`
<br />`0: OBJECT 	- Object to apply variables`
<br />`1: STRING	- name of the action`
<br />`2: CODE	- code of action, where  [@Target, @Caller, @ID, @Arguments]`
<br />`3: NUMBER	- radius of the action (default = 10)`
<br />`4: STRING	- condition of action, where  _target (unit to which action is attached to) and _this (caller/executing unit) (default = true)`
<br />`5: NUMBER	- priority of the action (default = 6)`
<br />`OUTPUT: NUMBER (ActionID)`
<br /><br />Apply an action to given object (same as addAction command)

***

#### dzn_fnc_assignInVehicle
`[@Unit, @Vehicle, @Role] call dzn_fnc_assignInVehicle`
<br /><br />`INPUT:`
<br />`0: OBJECT- unit `
<br />`1: OBJECT- vehicle to assign to`
<br />`2: STRING- role in vehicle: "driver", "gunner", "commander", "cargo", "turret1"`
<br />`OUTPUT:NULL`
<br /><br />Assign unit in given vehicle as given role.

***

#### dzn_fnc_createVehicle
`@Object = [ @Object or [@Pos, @Dir], @Classname, @Kit] call dzn_fnc_createVehicle dzn_fnc_createVehicle`
<br /><br />`INPUT:`
<br />`0: OBJECT or ARRAY	- reference object or [ Position, Direction ]`
<br />`1: STRING	- classname of the vehicle`
<br />`2: STRING	- dzn_gear kit name`
<br />`OUTPUT: OBJECT (created vehicle)`
<br /><br />Safely creates unit on given position, sets direction.

***

#### dzn_fnc_createVehicleCrew
`@Group = [@Vehicle, @Side,  @Roles, @Kit, @Skill] call dzn_fnc_createVehicleCrew dzn_fnc_createVehicleCrew`
<br /><br />`INPUT:`
<br />`0: OBJECT	- vehicle to apply crew`
<br />`1: SIDE	- side of the unit`
<br />`2: ARRAY of strings	- array of roles in vehicle: "driver", "gunner", "commander", "cargo", "turret1" (e.g. ["driver", "gunner"])`
<br />`3: STRING	- (optional) name of the dzn_gear kit`
<br />`4: NUMBER	- (optional) skill level of the crew`
<br />`OUTPUT: GROUP (crew group)`
<br /><br />Create given crew roles and assign them in given vehicle. Optional dzn_gear kit may be assigned.

***

#### dzn_fnc_getByPath
`@Value = [@Hash, @Path, @DefaultValue, @DefaultOnError] call dzn_fnc_getByPath`
<br /><br />`INPUT:`
<br />`0: HashMap or Array - HashMap to search`
<br />`1: Array  - Path to key as array (e.g. ["Node", "Key"])`
<br />`2: Any              - (optional) Default value of target key, if missing`
<br />`3: Any              - (optional) Default value to return, if path is incorrect (e.g. some nodes are missing)`
<br />`OUTPUT:	Any (value of the key)`

<br />Return value from given path in hashmap.
Function walks through given path of nested hashmaps or arrays and selects specific node/index on each step until reaches target key. Then return it's value or defaults if misssing.

Optionally return given default if there is no value found under the last key (or given array index is out of range).

Optionally return given default if some node in path is missing (or given array index is out of range).

Path (array) format rules:
- Path's keys may be any data types (see https://community.bistudio.com/wiki/HashMapKey)
- Each node should be separate element of the array (e.g. `['NODE_A', 'Key']`)
- For nested hashmap use key name (e.g. `['NODE_A', 'NODE_B', 'Key']`)
- For nested array use index (e.g. `['NestedArray', 1]`)
- For scalar (numeric) hashmap keys use numbers as is (e.g. `['NODE_A', 1337]`)


<br /><br />`EXAMPLE:`
<br />
```sqf
_val = [_hash, ["NodeA", "NodeB", "Key1"], 10] call dzn_fnc_getByPath; // Return some value or 10, if Key1 is missing.

_val = [_hash, ["NodeArray", 2, 3], 12, 100] call dzn_fnc_getByPathl 
// return some value from nested arrays.
// return 100 if "NodeArray" is missing or doesn't have element at index 2
// return 12 if array at index 2 of "NodeArray" doesn't have element with index 3
```

***

#### dzn_fnc_getComposition
`[@Pos3d OR @Object, @Radius] call dzn_fnc_getComposition`
<br /><br />`INPUT:`
<br />`0: Array or Oobject 	- anchor position or object`
<br />`1: Number 		- radius in meters`
<br />`OUTPUT:	Composition array (in format [ 
			@Classname
			, @DirFromBasePoint
			, @DistanceFromBasepoint
			, @Orientation
			, @Height
			, @SimalationEnabled
			, @CodeToExecute  ( {} by default )
			, @StickedToSurface (true by default)
		])`
<br /><br />Creates composition array to spawn via dzn_fnc_setComposition. Basepoint is aligned directly North (000). Array is copied to clipboard as well.

***

#### dzn_fnc_getMissionParametes
`call dzn_fnc_getMissionParametes`
<br /><br />`OUTPUT: None`
<br /><br />Convert mission parameters classes to variables of the same name

***

#### dzn_fnc_getPosOnGivenDir
`[getPos player, 270, 1000] call dzn_fnc_getPosOnGivenDir`
<br /><br />`INPUT:`
<br />`0: Pos3d 		- StartPos`
<br />`1: Number 		- Direction from start pos`
<br />`2: Number		- Distance from start pos`
<br />`OUTPUT:	ARRAY Pos3d`
<br /><br />Return position on given direction and distance from base point

***

#### dzn_fnc_getValueByKey
`@Value = [@Array, @Key] call dzn_fnc_getValueByKey`
<br /><br />`INPUT:`
<br />`0 (ARRAY)	- key-value array to search`
<br />`1 (STRING)	- key string to found`
<br />`OUTPUT: Value related to key (STRING, NUMBER or ARRAY)`
<br /><br />Return value by key from key-value array (e.g. ["Gunner", ["John", 25]] - return ["John", 25] by key "Gunner")

***

#### dzn_fnc_inString
`[@StringToFind, @SourceString] call dzn_fnc_inString`
<br /><br />`INPUT:`
<br />`0: STRING	- string to be found`
<br />`1: STRING	- string to search in`
<br />`OUTPUT: Boolean (true when string is found)`
<br /><br />Find a string within a string (case insensitive)

***

#### dzn_fnc_isCombatCrewAlive
`@IsAlive = @Vehicle call dzn_fnc_isCombatCrewAlive`
<br /><br />`INPUT:`
<br />`0: VEHICLE		- vehicle to check`
<br />`OUTPUT: BOOL`
<br /><br />Check if Gunner and Commander of vehicle are alive

***

#### dzn_fnc_parseSFML
`@Hash = [@Input, @Mode] call dzn_fnc_parseSFML`
<br /><br />`INPUT:`
<br />`0: STRING - path to file to parse (for LOAD_FILE and PREPROCESS_FILE modes) OR comma-separated oneliner with properties to parse (PARSE_LINE mode).`
<br />`1: STRING - mode to apply (optional):`
<br />`            1) "LOAD_FILE" -- tries to load file from path given in @Input and parse it. Default mode.`
<br />`            2) "PREPROCESS_FILE" -- tries to load & preprocess file from given path (using Arma 3 preprocessor) and parse.`
<br />`            3) "PARSE_LINE" -- parse given Input string.`
<br />`2: ANY - argument to pass to expression data type parsing scope as _this.
<br />`OUTPUT: HASHMAP - map of the parsed settings. Each section will be available under it's key.`

<br /><br />Parses SFML (YAML-like) settings file to HashMap. 

HashMap will also contain some special cases with system info:
- `#SOURCE` key - string with path to parsed file or inpuit (same as function argument).
- `#ERRORS` key - array of parsing errors in format:
<br />`[_errorCode, _lineNo, _lineContent, _reason, (optional) _param1, ... , _paramN].`
<br />where:
<br />`_errorCode` - (number) error code from \dzn_commonFunctions\functions\common\SFMLParser.hpp
<br />`_lineNo` - (number) line number
<br />`_lineContent` - (string) content of the parsed line
<br />`_reason` - (string) human readable reason of the error
<br />`_param1..n` - (any) additional parameter of the error. Optional.


<br /><br />`EXAMPLES:`
<br />
```sqf
_settings = ["dzn_tSFramework\Modules\Chatter\Settings.yaml"] call dzn_fnc_parseSFML;

_props = ["myStr: Some text, myNum: 22", "PARSE_LINE"] call dzn_fnc_parseSFML;
// (_props get "myNum") = 22
// (_props get "myStr") = "Some text"
```
<br />**Version:** `1.5`

***

#### dzn_fnc_playAnimLoop
`[@Unit, @Animation, @Condition, @IsGlobal] call dzn_fnc_playAnimLoop`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Unit animation will be applied to`
<br />`1: STRING	- Name of the animation`
<br />`2: STRING	- Condition to loop animation (_this as reference to unit)`
<br />`3: BOOLEAN	- Is global execution needed`
<br />`OUTPUT: `
<br /><br />Run looped animation until condition return True.

***

#### dzn_fnc_selectAndRemove
`@Element = @Array call dzn_fnc_selectAndRemove`
<br /><br />`INPUT:`
<br />`0: ARRAY	- Array`
<br />`OUTPUT: ANY (array element)`
<br /><br />Select random element, remove it from array and return selected element

***

#### dzn_fnc_setByPath
`@Result = [@Hash, @Path, @Value, @ForceAdd?] call dzn_fnc_setByPath`
<br /><br />`INPUT:`
<br />`0: HashMap or Array	- Structure to update`
<br />`1: Array	- Path to target key as array (e.g. ["Node", "Key"])`
<br />`2: Any	- Value to set`
<br />`3: Boolean	- (optional) On True - will add Key/Index and expected nodes if some of it is missing in the given structure. Default is false.`
<br />`OUTPUT: Boolean - operation result (true - on success, false - on fail);`
<br /><br />Sets given value to given path in hashmap/array.  Function walks though given path of nested hashmaps or arrays and selects specific node/index on each step until reaches target key. Then sets given value to this key.  

Optionally adds new nodes and key if nodes from given path are missing in the hash/array.  

Path format rules:
- Path's keys may be any data types (see https://community.bistudio.com/wiki/HashMapKey)
- Each node should be separate element of the array (e.g. ['NODE_A', 'Key'])
- Last element in path should be a hashmap's key or index of array's element
- For nested hashmap use key name (e.g. ['NODE_A', 'NODE_B', 'Key'])
- For nested array use index (e.g. ['NestedArray', 1])
- When using @ForceAdd flag to add new key:
    - to add key to HashMap - use any HashMapKey data type as node name
    - to add element to Array - use integer as index or -1 to push back to the tail of the array
- When using @ForceAdd flag to add new nodes in the middle:
    - to add HashMap node to hashmap node - use any HashMapKey data type as node name (e.g. ["NodeA", "NodeB" ])
    - to add Array node to hashmap node - use key name as string with `[]` in the tail of the node name (e.g. ["NodeA", "NodeArray[] , 1]")         
    - to add HashMap node to array node - use any HashMapKey data type as node name (e.g. ["NodeArray", 1, "NestedNode" , "Key"])
    - to add Array node to array node - use `index[]` syntax (e.g. ["NodeArray", "2[]" , -1]) to add array into specific position. Or use `[]` syntax to add array in the end (push back, e.g. ["NodeArray", "[]" , -1])

<br /><br />`EXAMPLES:`
<br />
```sqf
[_hash, ["NodeA", "NodeB", "Key1"], 35] call dzn_fnc_setByPath; // Sets Key1 = 35
[_hash, ["NestedArray", 1], 15] call dzn_fnc_setByPath; // Sets 15 to 1st element of the nested array of the hashmap

_result = [_hash, ['NodeA', 'NodeB', 'Key99'], "New value!"] call dzn_fnc_setByPath; // _result = false, as 'Key99' doesn't exists
_result = [_hash, ['NodeA', 'NodeB', 'Key99'], "New value!", true] call dzn_fnc_setByPath; // _result = true, adds Key99 = "Nee value!" to nested NodeB

_result = [_hash, ["NodeA", "Nested[]", -1], 333, true] call dzn_fnc_setByPath; // true
// In this example _hash has NodeA key, with hashmap in it. But NodeA doesn't contain "Nested" key.
// Functinon adds a new array to HashMap "NodeA" under key "Nested", and then sets it's first element to 333
```

***

#### dzn_fnc_setComposition
`[ @BasicPointObject OR [@Pos, @Direction], @CompositionArray] call dzn_fnc_setComposition`
<br /><br />`INPUT:`
<br />`0: Array or Oobject 	- anchor [Position, Direction] or object`
<br />`1: Array 		- Composition array (in format [`
<br />` 		0 @Classname (STRING)`
<br />` 		1 , @DirFromBasePoint (NUMBER) - relative direction from basepoint to object`
<br />` 		2 , @DistanceFromBasepoint (NUMBER) - relative distance from basepoint to object`
<br />` 		3 , @Orientation (NUMBER) - direction of objects`
<br />` 		4 , @Height (NUMBER) - height of objects above the ground level`
<br />` 		5 , @SimalationEnabled (BOOL) - is simulation enabled for object`
<br />` 		6 , @CodeToExecute (CODE) - code to execute, where _this will refer to object`
<br />` 		7 , @StickedToSurface (BOOL) - if true or not given - stick object to surface normal, if false - place like flat`
<br />`	]`
<br />`OUTPUT:	Array (list of spawned Objects)`
<br /><br />Spawn Composition array objects at given anchor point, aligned given direction.

***

#### dzn_fnc_setValueByKey
`[@Array, @Key, @NewValue] call dzn_fnc_setValueByKey`
<br /><br />`INPUT:`
<br />`0 (ARRAY)- key-value array to update`
<br />`1 (STRING)- key string to update`
<br />`2 (STRING, NUMBER or ARRAY) - new value to be set`
<br />`OUTPUT: None`
<br /><br />Update key-value array with given value for given key.

***

#### dzn_fnc_setVars
`[ @Object, [ [@Varname, @Value, @Global], ... ], @Override ] call dzn_fnc_setVars dzn_fnc_setVars`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Object to apply variables`
<br />`1: ARRAY	- array of variables to apply in format [[@Varname(STRING), @Value(ANY), @Global(BOOL)]], e.g. [["name", "John Doe", false]]`
<br />`2: BOOL	- (optional) force override variable. True if not passed - overrides existing variable, false - do not override.`
<br />`OUTPUT: NULL`
<br /><br />Apply a list of variables to given object. If @Override = false - doesn't update existing variables.

***

#### dzn_fnc_setVelocityDirAndUp
`[@Object, @Direction, @Angle, @Velocity] call dzn_fnc_setVelocityDirAndUp`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Object `
<br />`1: NUMBER	- Direction`
<br />`2: NUMBER	- Angle from horizon (+ to up, - to down)`
<br />`3: NUMBER	- Velocity to be given to oject in direction of it's Y-axis (forward)`
<br />`OUTPUT: NULL`
<br /><br />Direct object to the given direction and angle, and apply velocity (e.g. throw item)

***

#### dzn_fnc_stringify
`@Result = [@Data, @StrongTypes] call dzn_fnc_stringify`
<br /><br />`INPUT:`
<br />`0: ANY	- Data to be stringified`
<br />`1: ARRAY	- list of data types that should be stringified strongly (if not listed - weak stringification will be applied)`
<br />`OUTPUT: STRING (stringified data)`
<br /><br />Converts input data to string. E.g. data -> weak -> strong:
<br />    

    DATA            WEAK           STRONG 
    "string"        "string"       """string"""
    { code }        "{ code }"     "code"
    [A,r,r,a,y]     "[A,r,r,a,y]"  "A,r,r,a,y"
    5               "5"            "5"

***

#### dzn_fnc_runLoop
`[@Args, @Code, @Delay, @ExitCondition, @IsCall?] spawn dzn_fnc_runLoop`
<br /><br />`INPUT:`
<br />`0: ANY	- Arguments passed to code as _this`
<br />`1: CODE	- Code to execute`
<br />`2: NUMBER	- (optional) Delay in seconds between loop iteration. Default: 15.`
<br />`3: CODE	- (optional) Condition code that return BOOLEAN; on True - exits loop. Arguments passed to code as _this.`
<br />`4: BOOLEAN	- (optional) Should code be called (true) or spawned (false)`
<br />`OUTPUT: NONE`
<br /><br />Runs code in loop with given timeout. If condition is met -- exits loop.

***

#### dzn_fnc_report
`[@Outputs, @Message, @MessageArg1, @MessageArg2, ..., @MessageArgN] call dzn_fnc_report;`
<br /><br />`INPUT:`
<br />`0: STRING - comma-separated list of outputs. Possible values:`
<br />`            sideChat, systemChat, hint -- show message via selected channel`
<br />`            RPT -- log message via (diag_log text)`
<br />`            error -- log message via (BIS_fnc_error)`
<br />`1: STRING - message to show. May have wildcard symbols and will be formatted via (format) command.`
<br />`2: NUMBER	- (optional) Delay in seconds between loop iteration. Default: 15.`
<br />`2...N: ANY - arguments for message formatting.`
<br />`OUTPUT: NONE`
<br /><br />Runs code in loop with given timeout. If condition is met -- exits loop.
<br/><br /> Example:
```sqf
// Prints error to RPT and shows via BIS_fnc_error
["error, rpt", "Error in argument [%1] definition", _argName] call dzn_fnc_report; 
```
<br>**Version:** `1.5`