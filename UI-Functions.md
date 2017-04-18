* [dzn_fnc_ShowMessage](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showmessage)
* [dzn_fnc_ShowProgressBar](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showprogressbar)
* [dzn_fnc_ShowBasicDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showbasicdialog)
* [dzn_fnc_ShowAdvDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showadvdialog)
* [dzn_fnc_ShowChooseDialog](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_showchoosedialog)
* [dzn_fnc_CountTextLines](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_counttextlines)
* [dzn_fnc_AddDraw3d](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_adddraw3d)
* [dzn_fnc_RemoveDraw3d](https://github.com/10Dozen/dzn_commonFunctions/wiki/UI-Functions#dzn_fnc_removedraw3d)

***

#### dzn_fnc_ShowMessage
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

***

#### dzn_fnc_ShowProgressBar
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
<br />`EXAMPLES:`
<br />    

    [0,10,2.5,"BOTTOM", { hint format ["Completed with %1!", _this]; }, "Argument - Hello!"] spawn dzn_fnc_ShowProgressBar

***

#### dzn_fnc_ShowBasicDialog
`@DialogResult = [[@Text, @BG_Color], [@Button1Text, @Button1_BG_Color, @Button1TextColor], [@Button2Text, @Button2_BG_Color, @Button2TextColor]] call dzn_fnc_ShowBasicDialog;`
<br /><br />`INPUT:`
<br />`0: ARRAY		- Array of the Text (STRING) and Array of Background color params (in format [@Red, @Green, @Blue, @Alpha] (0.0 to 1.0))`
<br />`1: ARRAY		- Array of OK-button label text (STRING), OK-button color params and OK-button text color params`
<br />`2: ARRAY		- Array of CANCEL-button label text (STRING), CANCEL-button color params and CANCEL-button text color params`
<br />`OUTPUT: BOOLEAN (user choice)`
<br /><br />Show "OK"/"Yes-No" dialog and return user choice. If BG_color/textColor arguments are not passed -- defaults are used.
<br />`EXAMPLES:`
<br />    

    [] spawn {Result = [["Do you agree?"], ["Yes"], ["No"]] call dzn_fnc_ShowBasicDialog;};
    [] spawn {Result = [["Do you agree?", [.2,.1,.1,.5]], ["Yes"], ["No"]] call dzn_fnc_ShowBasicDialog;};
    [] spawn {Result = [["<t color='#AAAAAA' align='left'>Do you agree?</t>", [.2,.1,.1,.5]], ["Yes", [.0,.4,.1,.5]], ["No",[.4,.0,.0,.5]]] call dzn_fnc_ShowBasicDialog;};


***

#### dzn_fnc_ShowAdvDialog
`[@Item1, @Item2, ... , @ItemN] call  dzn_fnc_ShowAdvDialog`
<br /><br />`INPUT:`
<br />`OUTPUT: NULL`
<br /><br />Displays dialog with selected elements and inputs, allows to read entred values (e.g. to use on button click). 	 	<br />Item types and syntax: 
<br />    

    [ 0@LineNo, 1@Type("HEADER"), 2@Title, 3@(optional)TextStyling, 4@(optional)TileStyling ]
    [ 0@LineNo, 1@Type("LABEL"), 2@Title, 3(optional)@TextStyling, 4(optional)@TileStyling ]
    [ 0@LineNo, 1@Type("BUTTON"), 2@Title, 3@Code, 4@(optional)TextStyling, 5@(optional)TileStyling, 6@(optional)ActiveTileStyling ]
    [ 0@LineNo, 1@Type("DROPDOWN"), 2@ListItems, 3@(optional)ExpressionsPerItem, 4@(optional)TextStyling, 5@(optional)TileStyling ]
    [ 0@LineNo, 1@Type("LISTBOX"), 2@ListItems, 3@(optional)ExpressionsPerItem, 4@(optional)TextStyling, 5@(optional)TileStyling ]
    [ 0@LineNo, 1@Type("CHECKBOX"), 2@(optional)TextStyling, 3@(optional)TileStyling ]
    [ 0@LineNo, 1@Type("INPUT"), 2@(optional)TextStyling, 3@(optional)TileStyling ]
    [ 0@LineNo, 1@Type("SLIDER"), 2@[@Min,@Max,@Current], 3@(optional)TextStyling, 4@(optional)TileStyling ]
    
, where: 
<br />    

    Type (STRING) - "HEADER", "LABEL","BUTTON","DROPDOWN","LISTBOX","CHECKBOX","INPUT","SLIDER"
    Title (STRING) - displayed name of element (label, header, button name)
    ListItems (ARRAY) - array of elements names for DROPDOWN and LISTBOX
    [@Min,@Max,@Current] - scalar values for SLIDER
    Code (CODE)	 - code to execute on button click (all dialog values are available as _this. To close dialog - use closeDialog 2)
    ExpressionsPerItem (ARRAY)	- array of code for each item in list for DROPDOWN or LISTBOX
    TextStyling (ARRAY)		- [@ColorRGBA, @Size, @Font] of element 
    TileStyling (ARRAY)		- [@ColorRGBA, @Height] of element's background
    ActiveTileStyling (ARRAY)	- [@ColorRGBA, @Size, @Font] of element (INPUT) on click 
    
_this in Button Code is an array of values formatted as: 
<br />    

    INPUT			- [@InputText (STRING)]
    DROPDOWN or LISTBOX	- [@SelectedItemID (SCALAR), @SelectedItemText (STRING), @ExpressionPerItem (ARRAY of CODE)]
    CHECKBOX		- [@IsChecked (BOOL)]
    SLIDER			- [@SelectedValue (SCALAR), [@MinimumValue (SCALAR), @MaximumValues (SCALAR)]]
    

Values are listed in order they where added (e.g. from line 0 to 5) and can be reffered as _this select 0 for 1st input item, _this select 6 for 7th input item and so on.	 	
<br />`EXAMPLES:`
<br />    

    [
		[0, "HEADER", "Dynamic Advanced Dialog"]
		, [1, "LABEL", "Select teleport position"]
		, [1, "DROPDOWN", ["Airfield", "Mike-26", "Kamino Firing range"], [tp1,tp2,tp3]]
		, [2, "LABEL", ""]
		, [3, "BUTTON", "Teleport", { 
			private _dropdownInput = _this select 0;
			player setPos (getPos ((_dropdownInput select 2) select (_dropdownInput select 0)));
		}]
	] call dzn_fnc_ShowAdvDialog


***

#### dzn_fnc_ShowChooseDialog
`@DialogResult = [@DialogLabel, @ListOfInputs] call dzn_fnc_ShowChooseDialog`
<br /><br />`INPUT:`
<br />`0: STRING		- dialog label`
<br />`1: ARRAY			- array of inputs in format:`
<br />`			[@DropdownLabel (STRING), [ @Option1 (STRING), @Option2 (STRING)]] - dropdown input`
<br />`			[@DInputLabel (STRING), []]`
<br />`OUTPUT: ARRAY of answers`

Show dialog with Dropdowns and/or Text inputs.
<br />  Return [] on Cancel.
<br />  Return -1 for empty Inputs.
<br />  Return String (input text) for non-empty Inputs.
<br />  Return Number (id of selected element) for List inputs.
<br />`EXAMPLES:`
<br /> 

    DialogResult = ["Dialog Title",[["DropdownLabel", ["Option1", "Option2", "Option3", "Option4"]]]] call dzn_fnc_ShowChooseDialog;
    DialogResult = ["Dialog Title",[["InputLabel", []]]] call dzn_fnc_ShowChooseDialog;



***

#### dzn_fnc_CountTextLines
`@Number = [@Text, @LineWidth] call dzn_fnc_countTextLines`
<br /><br />`INPUT:`
<br />`0: STRING		- Text (may be not-parsed StructuredText e.g. "Line1<br/>Line2")`
<br />`1: NUMBER		- Width of the line (chars per line)`
<br />`OUTPUT: NUMBER (number of the lines in given text)`

Calculate how many lines of given width (in chars) contains in the given text.

***

#### dzn_fnc_addDraw3d
`@ID = [@Object , [@Text, @(optional)ColorRGBA, @(optional)Size, @(optional)Font, @(optional)Align], (optional) @PositionTemplate or @PositionExpression , (optional) @VisibilityCondition , (optional) @ChangeSizeOnDistnaceExpression ] call dzn_fnc_addDraw3d dzn_fnc_addDraw3d`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Object to attach Draw3d label`
<br />`1: ARRAY	- Text and styling settings in format [@Text (STRING or CODE), (@ColorRGBA (ARRAY or CODE), @Size (SCALAR), @Font (STRING), @Align (STRING))].  For @Text(CODE) - code should return STRING; @ColorRGBA(CODE) - code should return ARRAY (_this is the reference to object)`
<br />`2: STRING or CODE	- (optional) Position template ("ovehead","top","under","middle","direct") or Code, where _this is the reference to object, should return Pos3d (e.g. [1000,1000,10] or [visiblePosition _this select 0, visiblePosition _this select 1, visiblePosition _this select 2] )`
<br />`3: CODE or STRING	- (optional) Visibility condition code, should return BOOL (true/false).`
<br />`4: CODE or STRING	- (optional) Expression of changing size depending on distance, should return SCALAR (number). _this is the reference to object. To disable size change set "1" or {1}`
<br />`OUTPUT: ID of Draw3d (SCALAR)`
<br /><br />Add draw3d action on each frame for selected item and with given parameters.
<br />`EXAMPLES:`
<br /> 

    _id = [gl1,["Gunner"]] call dzn_fnc_addDraw3d;
    _id = [gl1,[{primaryWeapon _this}], "TOP",{alive _this}] call dzn_fnc_addDraw3d;
    _id = [gl1, ["Gunner", 1, "PuristaLight"]], {[visiblePosition _this select 0, visiblePosition _this select 1, 5]}] call dzn_fnc_addDraw3d;


***

#### dzn_fnc_RemoveDraw3d
`@ID or @Object or [] call dzn_fnc_RemoveDraw3d`
<br /><br />`INPUT:`
<br />`0: SCALAR or OBJECT or ARRAY	- ID of draw3d that should be removed, or OBJECT for which all draw3d shoule be removed, or [] to remove all added draw3ds`
<br />`OUTPUT: NULL`
<br /><br />Removes draw3d handler by ID or Obejct; Removes all added draw3d if no argument passed 
<br />`EXAMPLES:`
<br /> 

    155334 call dzn_fnc_RemoveDraw3d;
    player call dzn_fnc_RemoveDraw3d;
    [] call dzn_fnc_RemoveDraw3d;
