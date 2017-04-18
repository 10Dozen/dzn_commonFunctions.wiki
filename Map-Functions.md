* [dzn_fnc_createMarkerIcon](https://github.com/10Dozen/dzn_commonFunctions/wiki/Map-Functions#dzn_fnc_createmarkericon)
* [dzn_fnc_getMapGrid](https://github.com/10Dozen/dzn_commonFunctions/wiki/Map-Functions#dzn_fnc_getmapgrid)
* [dzn_fnc_getPosOnMapGrid](https://github.com/10Dozen/dzn_commonFunctions/wiki/Map-Functions#dzn_fnc_getposonmapgrid)

***

#### dzn_fnc_createMarkerIcon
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

***

#### dzn_fnc_getMapGrid
`@MapGrid(String) = @Pos2d/3d call dzn_fnc_getMapGrid;`
<br /><br />`INPUT:`
<br />`0: POS2D/POS3d		- Position 2d/3d`
<br />`OUTPUT: STRING`
<br /><br />Return map grid position (10 m accuracy) in format XXXX YYYY (e.g. [1234.23, 54321.23, 32.322] to "0123 5432")


***

#### dzn_fnc_getPosOnMapGrid
`@Pos3d = @MapGrid(String) call dzn_fnc_getPosOnMapGrid`
<br /><br />`INPUT:`
<br />`0: STRING		- Map grid string (e.g. "0123 4567")`
<br />`OUTPUT: Pos 3d (ATL)`

Convert Map Grid string to Pos 3d at 0 height ATL (e.g. "0123 5432" to [1230, 54320, 0])
