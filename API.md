* [dzn_fnc_getValueByKey](https://github.com/10Dozen/dzn_commonFunctions/wiki/API#dzn_fnc_getvaluebykey)


##### dzn_fnc_getValueByKey
`@Value = [@Array, @Key] call dzn_fnc_getValueByKey`

Return value by key from key-value array (e.g. ["Gunner", ["John", 25]] - return ["John", 25] by key "Gunner")
	0 (ARRAY)	- key-value array to search
	1 (STRING)	- key string to found
	OUTPUT: Value related to key (STRING, NUMBER or ARRAY)

