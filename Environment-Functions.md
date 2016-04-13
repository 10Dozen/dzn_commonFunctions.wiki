* [dzn_fnc_addViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_addViewDistance)
* [dzn_fnc_reduceViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_reduceViewDistance)
* [dzn_fnc_setDateTime](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setDateTime)
* [dzn_fnc_setFog](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setFog)
* [dzn_fnc_setWeather](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setWeather)

***

##### dzn_fnc_addViewDistance
`[(@ViewDistance add), (@ViewObjectDistance add)] call dzn_fnc_addViewDistance`
<br /><br />`INPUT:`
<br />`0: NUMBER (optional) - Meters to add to View Distance`
<br />`1: NUMBER (optional) - Meters to add to View Object Distance`
<br />`OUTPUT: NULL`

Increase View Distance and View Object Distance of the player. Limited to 15 km of view Distance and 7.5km of view object distance.
<br />Default step is [1000, 500].

##### dzn_fnc_reduceViewDistance
`[(@ViewDistance reduce), (@ViewObjectDistance reduce)] call dzn_fnc_addViewDistance`
<br /><br />`INPUT:`
<br />`0: NUMBER (optional) - Meters to reduce to View Distance`
<br />`1: NUMBER (optional) - Meters to reduce to View Object Distance`
<br />`OUTPUT: NULL`

Reduce View Distance and View Object Distance of the player. Limited to 1 km of view Distance and 900m of view object distance.
<br />Default step is [1000, 500].

##### dzn_fnc_setDateTime
`[(@ViewDistance add), (@ViewObjectDistance add)] call dzn_fnc_addViewDistance`
<br /><br />`INPUT:`
<br />`0: NUMBER - Meters to reduce to View Distance`
<br />`0: NUMBER - Meters to reduce to View Object Distance`
<br />`OUTPUT: NULL`

Reduce View Distance and View Object Distance of the player. Limited to 15 km of view Distance and 7.5km of view object distance.

##### dzn_fnc_setFog
`@Marker = [@MarkerName, @MarkerPos, @Icon, @Color, @Text, @IsLocal] call dzn_fnc_createMarkerIcon`
<br /><br />`INPUT:`
<br />`0: STRING		- Name for the created marker`
<br />`1: POS3d			- Position of the marker`
<br />`2: STRING		- Marker icon`
<br />`2: STRING		- Marker color`
<br />`2: STRING		- Marker text`
<br />`2: BOOLEAN		- Create local marker?`
<br />`OUTPUT: Marker`

Create icon marker.

##### dzn_fnc_setWeather
`@Marker = [@MarkerName, @MarkerPos, @Icon, @Color, @Text, @IsLocal] call dzn_fnc_createMarkerIcon`
<br /><br />`INPUT:`
<br />`0: STRING		- Name for the created marker`
<br />`1: POS3d			- Position of the marker`
<br />`2: STRING		- Marker icon`
<br />`2: STRING		- Marker color`
<br />`2: STRING		- Marker text`
<br />`2: BOOLEAN		- Create local marker?`
<br />`OUTPUT: Marker`

Create icon marker.