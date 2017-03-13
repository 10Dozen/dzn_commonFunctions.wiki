* [dzn_fnc_ShowBasicDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showbasicdialog)
* [dzn_fnc_ShowChooseDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showchoosedialog)
* [dzn_fnc_ShowMessage](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showmessage)
* [dzn_fnc_CountTextLines](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_counttextlines)
* [dzn_fnc_ShowProgressBar](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showprogressbar)

***

##### dzn_fnc_ShowBasicDialog
`@DialogResult = [[@Text, @BG_Color], [@Button1Text, @Button1_BG_Color, @Button1TextColor], [@Button2Text, @Button2_BG_Color, @Button2TextColor]] call dzn_fnc_ShowBasicDialog;`
<br /><br />`INPUT:`
<br />`0: ARRAY		- Array of the Text (STRING) and Array of Background color params (in format [@Red, @Green, @Blue, @Alpha] (0.0 to 1.0))`
<br />`1: ARRAY		- Array of OK-button label text (STRING), OK-button color params and OK-button text color params`
<br />`2: ARRAY		- Array of CANCEL-button label text (STRING), CANCEL-button color params and CANCEL-button text color params`
<br />`OUTPUT: BOOLEAN (user choice)`
<br /><br />Show "OK"/"Yes-No" dialog and return user choice. If BG_color/textColor arguments are not passed -- defaults are used.
<br />    

    [] spawn {Result = [["Do you agree?"], ["Yes"], ["No"]] call dzn_fnc_ShowBasicDialog;};
    [] spawn {Result = [["Do you agree?", [.2,.1,.1,.5]], ["Yes"], ["No"]] call dzn_fnc_ShowBasicDialog;};
    [] spawn {Result = [["<t color='#AAAAAA' align='left'>Do you agree?</t>", [.2,.1,.1,.5]], ["Yes", [.0,.4,.1,.5]], ["No",[.4,.0,.0,.5]]] call dzn_fnc_ShowBasicDialog;};


##### dzn_fnc_ShowChooseDialog
`@DialogResult = [@DialogLabel, @ListOfInputs] call dzn_fnc_ShowChooseDialog`
<br /><br />`INPUT:`
<br />`0: STRING		- dialog label`
<br />`1: ARRAY			- array of inputs in format:`
<br />`			[@DropdownLabel (STRING), [ @Option1 (STRING), @Option2 (STRING)]] - dropdown input`
<br />`			[@DInputLabel (STRING), []]`
<br />`OUTPUT: An array containing the indices of each of the values chosen, or a null object if nothing was selected.`

Show dialog with Dropdowns and/or Text inputs.
<br />  Return [] on Cancel.
<br />  Return -1 for empty Input.
<br />  Return String (input text) for non-empty Input.
<br />  Return Number (id of selected element) for List input.
<br />
    DialogResult = ["Dialog Title",[["DropdownLabel", ["Option1", "Option2", "Option3", "Option4"]]]] call dzn_fnc_ShowChooseDialog;
    DialogResult = ["Dialog Title",[["InputLabel", []]]] call dzn_fnc_ShowChooseDialog;


##### dzn_fnc_ShowMessage
`[@Text or [@Text1,@Text2], @Position_Template or [@X, @Y, @DialogWidth(Chars), @LineHeight], @BG_Color, @Duration or @ConditionToHide] call dzn_fnc_ShowMessage`
<br /><br />`INPUT:`
<br />`0: STRING or ARRAY	- Text or array of lines to be shown (each line will be displayed as separate line)`
<br />`1: STRING or ARRAY	- Template of message ("TOP","MIDDLE","BOTTOM","HINT") or Array in format [X, Y, Width in chars, LineHeight (0.04 by default)] (all numbers)`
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

##### dzn_fnc_ShowProgressBar
`[@StartStep, @EndStep, @InterstepsDelay, @PositionTemplate, @ExecuteOnFinish, @Argument] spawn dzn_fnc_ShowProgressBar`
<br /><br />`INPUT:`
<br />`0: NUMBER	- Initial step value`
<br />`1: NUMBER	- Finish step value`
<br />`2: (Optional)NUMBER 	- Delay between steps in seconds (default is 1)`
<br />`3: (Optional)STRING or ARRAY	- Template name ("TOP","BOTTOM") or array of [X,Y,Width,Height] of progress bar. Default is "BOTTOM"`
<br />`4: (Optional)CODE	- Code to execute as progress bar reaches final step. Default is {}`
<br />`5: (Optional)ANY	- List of arguments or single argument to pass into code on finish. Can be reffered as _this. Default is nil.`
<br />`OUTPUT: NULL`
<br /><br />Displays customizable Progress bar. 0 is treated as initial step (so StartStep 1 means that at least 1 step was done already). Code can be executed (spawned) on finish, _this is referense for arguments array

##### dzn_fnc_CountTextLines
`@Number = [@Text, @LineWidth] call dzn_fnc_countTextLines`
<br /><br />`INPUT:`
<br />`0: STRING		- Text (may be not-parsed StructuredText e.g. "Line1<br/>Line2")`
<br />`1: NUMBER		- Width of the line (chars per line)`
<br />`OUTPUT: NUMBER (number of the lines in given text)`

Calculate how many lines of given width (in chars) contains in the given text.
