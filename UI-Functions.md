* [dzn_fnc_ShowBasicDialog](XXX#dzn_fnc_showbasicdialog)
* [dzn_fnc_ShowChooseDialog](XXX#dzn_fnc_showchoosedialog)
* [dzn_fnc_ShowMessage](XXX#dzn_fnc_showmessage)
* [dzn_fnc_CountTextLines](XXX#dzn_fnc_counttextlines)

***

##### dzn_fnc_ShowBasicDialog
`@MapGrid(String) = @Pos2d/3d call dzn_fnc_getMapGrid;`
<br /><br />`INPUT:`
<br />`0: POS2D/POS3d		- Position 2d/3d`
<br />`OUTPUT: STRING`
<br /><br />Return map grid position (10 m accuracy) in format XXXX YYYY (e.g. [1234.23, 54321.23, 32.322] to "0123 5432")


##### dzn_fnc_ShowChooseDialog
`@Pos3d = @MapGrid(String) call dzn_fnc_getPosOnMapGrid`
<br /><br />`INPUT:`
<br />`0: STRING		- Map grid string (e.g. "0123 4567")`
<br />`OUTPUT: Pos 3d (ATL)`

Convert Map Grid string to Pos 3d at 0 height ATL (e.g. "0123 5432" to [1230, 54320, 0])

##### dzn_fnc_ShowMessage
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

##### dzn_fnc_CountTextLines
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
