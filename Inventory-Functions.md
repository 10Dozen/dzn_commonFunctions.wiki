##### Inventory Functions
* [dzn_fnc_getItemDisplayName](https://github.com/10Dozen/dzn_commonFunctions/wiki/Inventory-Functions#dzn_fnc_getitemdisplayname)
* [dzn_fnc_getVehicleDisplayName](https://github.com/10Dozen/dzn_commonFunctions/wiki/Inventory-Functions#dzn_fnc_getvehicledisplayname)
* [dzn_fnc_addWhitelistedArsenal](https://github.com/10Dozen/dzn_commonFunctions/wiki/Inventory-Functions#dzn_fnc_addwhitelistedarsenal)
* [dzn_fnc_checkClassExists](https://github.com/10Dozen/dzn_commonFunctions/wiki/Inventory-Functions#dzn_fnc_checkClassExists)


***

#### dzn_fnc_getItemDisplayName
`@DisplayName =  @Classname call dzn_fnc_getItemDisplayName`
<br /><br />`INPUT:`
<br />`0 (STRING)	- classname of the item`
<br />`OUTPUT: String (Display name of the item)`
<br /><br />Return Display name of given item class (e.g. return "40 mm HE Grenade Round" for "1Rnd_HE_Grenade_shell" classname)

***

#### dzn_fnc_getVehicleDisplayName
`@DisplayName = @Classname call dzn_fnc_getVehicleDisplayName`
<br /><br />`INPUT:`
<br />`0 (STRING)	- classname of the vehicle`
<br />`OUTPUT: String (Display name of the vehicle)`
<br /><br />Return Display name of given vehicle class (e.g. return "Competitor" for "B_Competitor_F" classname)

***

#### dzn_fnc_addWhitelistedArsenal
`[@Box, @Whitelist] call dzn_fnc_addWhitelistedArsenal`
<br /><br />`INPUT:`
<br />`0 (OBJECT)	- object to add Arsenal action`
<br />`1 (ARRAY)	- whitelist of item's classnames`
<br />`OUTPUT: NULL`
<br /><br />Adds Arsenal action to given unit, arsenal items added according to whitelist.

***

#### dzn_fnc_checkClassExists
`@Exists? = [@Classname, @ConfigPath] call dzn_fnc_checkClassExists`
<br /><br />`INPUT:`
<br />`0: STRING        - classname to check.`
<br />`1: ARRAY         - path of the config nodes, e.g. ["CfgVehicles"] or ["CfgMyStuff", "Class1", "SubClass"]. Optional, default ["CfgVehicles"].`
<br />`OUTPUT: BOOLEAN (true if class found)`
<br /><br />Checks that given classname is present on given config path.
<br>**Version:** `1.5`
