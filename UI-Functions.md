* [dzn_fnc_ShowBasicDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showbasicdialog)
* [dzn_fnc_ShowChooseDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showchoosedialog)
* [dzn_fnc_ShowMessage](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showmessage)
* [dzn_fnc_CountTextLines](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_counttextlines)

***

##### dzn_fnc_ShowBasicDialog
`@MapGrid(String) = @Pos2d/3d call dzn_fnc_getMapGrid;`
<br /><br />`INPUT:`
<br />`0: POS2D/POS3d		- Position 2d/3d`
<br />`OUTPUT: STRING`
<br /><br />Return map grid position (10 m accuracy) in format XXXX YYYY (e.g. [1234.23, 54321.23, 32.322] to "0123 5432")


##### dzn_fnc_ShowChooseDialog
`@DialogResult = [@DialogLabel, @ListOfInputs] call dzn_fnc_ShowChooseDialog`
<br /><br />`INPUT:`
<br />`0: STRING		- dialog label`
<br />`1: ARRAY			- array of inputs in format:`
<br />`			[@DropdownLabel (STRING), [ @Option1 (STRING), @Option2 (STRING)]] - dropdown input`
<br />`			[@DInputLabel (STRING), []]`
<br />`OUTPUT: An array containing the indices of each of the values chosen, or a null object if nothing was selected.`

Show dialog with Dropdowns and/or Text inputs
<br />    

    DialogResult = ["Dialog Title",[["DropdownLabel", ["Option1", "Option2", "Option3", "Option4"]]]] call dzn_fnc_ShowChooseDialog;
    DialogResult = ["Dialog Title",[["InputLabel", []]]] call dzn_fnc_ShowChooseDialog;


##### dzn_fnc_ShowMessage
`[@Text or [@Text1,@Text2], @Position_Template or [@Array of XY, @DialogWidth(Chars)], @BG_Color, @Duration or @ConditionToHide] call dzn_fnc_ShowMessage`
<br /><br />`INPUT:`
<br />`0: STRING or ARRAY	- Text or array of lines to be shown (each line will be displayed as separate line)`
<br />`1: STRING or ARRAY	- Template of message ("TOP","MIDDLE","BOTTOM","HINT") or Array in format [X, Y, Width in chars] (all numbers)`
<br />`2: ARRAY			- Color and transperency of background in format [@Red, @Green, @Blue, @Alpha] (0.0 to 1.0) `
<br />`3: NUMBER or STRING	- Condition to hide message. Can be time (NUMBER) in seconds or condition (STRING)`
<br />`OUTPUT: NULL`

Show message of text or StructuredText as given template or at X,Y GUI position. Message will be shown for 15 seconds by default, or until given time or condition met.
<br />`EXAMPLES:`
<br />    

    ["Hello Kitty"] call dzn_fnc_ShowMessage;
    [ ["Hello Kitty", "Hello Again", "Hello Kitty-Kitty", "Hello-Hello"] ] call dzn_fnc_ShowMessage;
    [ ["<t color='#AAAAAA' align='left'>Hello Kitty</t><br />Hello Again<br /><t color='#AAAAAA' align='right'>Hello Kitty-Kitty</t><br />Hello-Hello"] ] call dzn_fnc_ShowMessage;
    ["Hello Kitty", "TOP", [0,0,.2,.8], 5] call dzn_fnc_ShowMessage;
    ["Hello Kitty", "MIDDLE", [0,0,.2,.8], "A > 0"] call dzn_fnc_ShowMessage;


##### dzn_fnc_CountTextLines
`@Number = [@Text, @LineWidth] call dzn_fnc_countTextLines`
<br /><br />`INPUT:`
<br />`0: STRING		- Text (may be not-parsed StructuredText e.g. "Line1<br/>Line2")`
<br />`1: NUMBER		- Width of the line (chars per line)`
<br />`OUTPUT: NUMBER (number of the lines in given text)`

Calculate how many lines of given width (in chars) contains in the given text.
