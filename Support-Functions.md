* [dzn_fnc_SelectFiremissionCharge](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_selectfiremissioncharge)
* [dzn_fnc_CancelFiremission](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_cancelfiremission)

***

#### dzn_fnc_SelectFiremissionCharge
`@FiremissionAttributes = [@Distance, @HeightDelta, @(optional)Charges] call dzn_fnc_SelectFiremissionCharge`
<br /><br />`INPUT:`
<br />`0: NUMBER	- Distance to target`
<br />`1: NUMBER	- Height of mortar position minus height of target position`
<br />`2: ARRAY	- (optional) List of charges velocities (in m/s), e.g. [66,149,208,259,305]`
<br />`OUTPUT: ARRAY of [@Angle (NUMBER), @Velocity (NUMBER), @TravelTime (NUMBER), @ChargeNo (NUMBER)]`
<br /><br />Calculate required angle and select appropriate charge (velocity) of round to reach target in given distance with given height difference
<br />`EXAMPLES:`
<br />    

    _firemissionCalculated = [2400, 22, [66,149,208,259,305]] call dzn_fnc_SelectFiremissionCharge;
    _firemissionCalculated = [1500, -45] call dzn_fnc_SelectFiremissionCharge;

***

#### dzn_fnc_CancelFiremission
`@Battery call  dzn_fnc_CancelFiremission`
<br /><br />`INPUT:`
<br />`0: OBJECT or ARRAY	- Object (artillery unit) or List of objects that should cancel their current firemission`
<br />`OUTPUT: NULL`
<br /><br />Cancel (stop) current firemission for selected artillery unit or units
<br />`EXAMPLES:`
<br />    

    Art1 call dzn_fnc_CancelFiremission;
    [Mortar4, Mortar5, Mortar6] call dzn_fnc_CancelFiremission;