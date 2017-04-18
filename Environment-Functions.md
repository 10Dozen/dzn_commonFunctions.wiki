* [dzn_fnc_addViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_addviewdistance)
* [dzn_fnc_reduceViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_reduceviewdistance)
* [dzn_fnc_setDateTime](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setdatetime)
* [dzn_fnc_setFog](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setfog)
* [dzn_fnc_setWeather](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setweather)

***

#### dzn_fnc_addViewDistance
`[(@ViewDistance add), (@ViewObjectDistance add)] call dzn_fnc_addViewDistance`
<br /><br />`INPUT:`
<br />`0: NUMBER (optional) - Meters to add to View Distance`
<br />`1: NUMBER (optional) - Meters to add to View Object Distance`
<br />`OUTPUT: NULL`

Increase View Distance and View Object Distance of the player. Limited to 15 km of view Distance and 7.5km of view object distance.
<br />Default step is [1000, 500].

***

#### dzn_fnc_reduceViewDistance
`[(@ViewDistance reduce), (@ViewObjectDistance reduce)] call dzn_fnc_addViewDistance`
<br /><br />`INPUT:`
<br />`0: NUMBER (optional) - Meters to reduce to View Distance`
<br />`1: NUMBER (optional) - Meters to reduce to View Object Distance`
<br />`OUTPUT: NULL`

Reduce View Distance and View Object Distance of the player. Limited to 1 km of view Distance and 900m of view object distance.
<br />Default step is [1000, 500].

***

#### dzn_fnc_setDateTime
`[@Daytime(0...24) , @Month (0..12), @Year(YYYY), @Day(1...28)] call dzn_fnc_setDateTime`
<br /><br />`INPUT:`
<br />`0: NUMBER or "RANDOM" - Number of daytime hour. "Random" to randomize 1...24.`
<br />`1: NUMBER or "RANDOM"- Number of the month. "Random" to randomize 1...12.`
<br />`2: NUMBER - Year.`
<br />`3: NUMBER (optional) - Day of the month. Randomized 1...28 if not passed.`
<br />`OUTPUT: NULL`

Set Date according to selected/randomized date-time.

***

#### dzn_fnc_setFog
`@FogType call dzn_fnc_setFog`
<br /><br />`INPUT:`
<br />`0: STRING or NUMBER		- {"Random","No","Light","Heavy"} or {0,1,2,3}`
<br />`OUTPUT: NULL`

[ServerSide] Set Fog according to given fog type (string or index).

***

#### dzn_fnc_setWeather
`@WeatherType call dzn_fnc_setWeather`
<br /><br />`INPUT:`
<br />`0: STRING or NUMBER	- {"Random","Clear","Cloudy","Overcast","Rain","Storm"} or {0,1,2,3,4,5}`
<br />`OUTPUT: NULL`

[ServerSide] Set and broadcast Weather according to given weather type (string or index).