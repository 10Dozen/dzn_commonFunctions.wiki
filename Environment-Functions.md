* [dzn_fnc_addViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_addviewdistance)
* [dzn_fnc_reduceViewDistance](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_reduceviewdistance)
* [dzn_fnc_setDateTime](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_setdatetime)
* [dzn_fnc_randomizeTime](https://github.com/10Dozen/dzn_commonFunctions/wiki/Environment-Functions#dzn_fnc_randomizeTime)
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

#### dzn_fnc_randomizeTime
`_date = [_initDate, _range] call dzn_fnc_randomizeTime`
<br />`_date = [_initDate, _namedRange] call dzn_fnc_randomizeTime`
<br />`_date = [_initDate, _index] call dzn_fnc_randomizeTime`
<br />`_date = [_initDate, _index, [_namedRange1, _namedRange2, ..., _namedRangeN]] call dzn_fnc_randomizeTime`
<br />`_date = [_initDate, _index, [_range1, _range2, ..., _rangeN]] call dzn_fnc_randomizeTime`
<br /><br />`INPUT:`
<br />`0: ARRAY of date [YYYY,MM,DD,HH,mm]	- Initial date (same as date command returns)`
<br />`1: ARRAY of 2 numbers OR STRING OR NUMBER	- (optional) Range to randomize OR Named range (see desc.) OR range index. Default: [0,24]`
<br />`2: ARRAY of ranges	- (optional) list of ranges [min,max] or named ranges ["day","night"]. Default: ["day", "night", "morning", "midday", "evening", "midnight", "random"]`
<br />`OUTPUT: ARRAY of date [YYYY,MM,DD,HH,mm] - date with randomized time`
<br /><br />Randomizes given date's time according to provided options.<br />   Depending on 2nd parameter, randomization may be applied differently:<br /> (a) Range array [min, max] - selects random from (min) to (max), e.g. [12, 16] -> 12:00...15:50, [23, 2] -> 23:00...1:50, [2, 23] -> 2:00 -> 22:50<br /> (b) Named range (string) - selects random from named range, calculated from sunrise/sunset time, valid options: "day", "night", "morning", "midday", "evening", "midnight", "random"; e.g. "night" -> approx. 20:00...5:50, "morning" -> approx. 6:00...9:55; invalid names falls back to "random" -> 0:00...23:50;<br /> (c) Range index (number) - index to select from named ranges or from provided ranges (named or range array), used to provide support for mission parameter; e.g.:<br />   - index 1 with no range provided (defaults used) -> "night", approx. 20:00...5:50;<br />    - index 2 with provided "day","night","morning" -> "morning", approx. 6:00...9:55;<br />   - index 0 with provided [0,3], [20,23] -> [0,3], 0:00...2:50  
<br /><br />`EXAMPLES:`
<br />

      _date = [date] call dzn_fnc_randomizeTime; // [2020,03,30,06,20]
      _date = [date, [10,14]] call dzn_fnc_randomizeTime; // [2020,03,30,12,45]
      _date = [date, "night"] call dzn_fnc_randomizeTime; // [2020,03,30,03,15]
      
      _date = [date, par_daytime, [[9,16], [21, 5], [0,24]]] call dzn_fnc_randomizeTime; // for par_daytime = 0 select from [9,16] range -> [2020,03,30,15,45]
      _date = [date, par_daytime, ["day","night","random"]] call dzn_fnc_randomizeTime; // for par_daytime = 1 select from night (depending on sunshine and sunrise time) -> [2020,03,30,22,00]
      
      _date = [date, par_daytime] call dzn_fnc_randomizeTime; // for par_daytime = 3 select from morning range -> [2020,03,30,08,45]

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