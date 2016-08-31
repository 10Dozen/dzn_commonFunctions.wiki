Add this code to `init.sqf` to get access to Get composition actions in action menu:
   
	fnc_getComposition = {
		params ["_pos","_r"];
		private _c = [_pos, _r] call dzn_fnc_getComposition;
		copyToClipboard (format [", [%1, %2]", _pos, _c]);
		
		[
			parseText format[
				"<t align='right' font='PuristaBold' size='1.1'>Composition copied (%1, %2 m)</t>"
				, if ((getPos player) isEqualTo _pos) then { "player" } else { "object" }
				, _r
			]
			, true, nil, 7, 0.2, 0
		] spawn BIS_fnc_textTiles;
	};

	player addAction [
		"GET Composition: on Player, 20m"
		, {
			[getPos player, 20] call fnc_getComposition;
		}
	];

	player addAction [
		"GET Composition: on Cursor, 20m"
		, {
			[getPos cursorTarget, 20] call fnc_getComposition;
		}
	];

	player addAction [
		"GET Composition: on Player, 40m"
		, {
			[getPos player, 40] call fnc_getComposition;
		}
	];

	player addAction [
		"GET Composition: on Cursor, 40m"
		, {
			[getPos cursorTarget, 40] call fnc_getComposition;
		}
	];