* [dzn_fnc_ArtilleryFiremission](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_artilleryfiremission)
* [dzn_fnc_SelectFiremissionCharge](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_selectfiremissioncharge)
* [dzn_fnc_CancelFiremission](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_cancelfiremission)
* [dzn_fnc_SpawnShell](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_spawnshell)
* [dzn_fnc_setShellFlareEffectGlobal](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_setshellflareeffectglobal)
* [dzn_fnc_setShellFlareEffect](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_setshellflareeffect)
* [dzn_fnc_StartVirtualFiremission](https://github.com/10Dozen/dzn_commonFunctions/wiki/Support-Functions#dzn_fnc_startvirtualfiremission)

***
#### dzn_fnc_ArtilleryFiremission
`[@Battery, @TargetingParams, @FireParams, @(optional)IsBarrageFire, @(optional)ConditionToRun] spawn dzn_fnc_ArtilleryFiremission`
<br /><br />`INPUT:`
<br />`0: OBJECT or ARRAY	- Artillery unit or List of artillery units`
<br />`1: ARRAY or TRIGGER	- Targeting parameters as Trigger or List of Triggers, or [Pos3d, Radius] to represent area that should be attacked`
<br />`2: ARRAY	- Array of fire parameters in format [@Number of salvos, @Delay between salvos (seconds), @(optional)Round type (from artillery unit magazines)]. For negative @Number of salvos - no magazine ammo will be spent on firing; @Delay cannot be lower than 8 seconds.`
<br />`3: BOOL	- (optional) True for barrage fire or False to make units shoot continuously. For example, for 3 barrels battery, 2 salvos  with delay 10: (barrage) 3 shots, 10 seconds delay, 3 shots; (continuous) 1st barrel shot, 3.3 second delay, 2nd barrel shot, 3.3 second delay, 3rd barrel shot, 3.3 second delay, etc.`
<br />`4: CODE	- (optional) Condition to allow firemission, should return BOOL(true/false). Code will be executed for each gun to decide is it able to continue firemission (_this will be the reference for the gun)`
<br />`OUTPUT: NULL`
<br /><br />Assign firemission to artillery units. Unit will sent shells to the randomly selected position in given target area (trigger/triggers or position and radius).  Unit may or may not use real magazines (e.g. infinite artillery firing).
<br />`EXAMPLES:`
<br />    

    // 1 barrel, 2 salvos of HE, barrage fire each 15 seconds
    [Mortar1, [getPos target, 25], [2, 15]] spawn dzn_fnc_artilleryFiremission;

    // 2 barrels, 6 salvos of Smoke, barrage fire each 10 seconds 
    [ [Art1,Art2], [Trg1,Trg2], [6, 10, "8Rnd_82mm_Mo_Smoke_white"]] spawn dzn_fnc_artilleryFiremission;

    // 5 barrels, 12 salvos of HE, continuous fire during 12*35=420 sec (7 minutes)
    [ [Art1, Art2, Art3, Art4, Art5], Trg1, [12, 35], false] spawn dzn_fnc_artilleryFiremission;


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

***

#### dzn_fnc_spawnShell
`@ShellObj = [@Pos2d/3d, (opt)@ShellType, (opt)@Dispersion, (opt)@IsMortar, (opt)@Height, (opt)@Velocity] call dzn_fnc_spawnShell`
<br /><br />`INPUT:`
<br />`0: POS2D/3D	- Position to spawn`
<br />`1: STRING	- (optional) Classname of the artillery round. E.g. "Sh_82mm_AMOS" (default) ,"Smoke_82mm_AMOS_White","Flare_82mm_AMOS_White"`
<br />`2: NUMBER	- (optional) Randomized radius. Default: 10`
<br />`3: BOOLEAN	- (optional) Is a mortar-caliber shell or howitzer (affects illumination round size). Default: true`
<br />`4: NUMBER	- (optional) Spawn altitude in meters. Default: 500`
<br />`5: NUMBER	- (optional) Shell initial vertical velocity. Does not affect illumination rounds. Default: -100`
<br />`OUTPUT: `
<br /><br />Spawn artillery shell of given type over the position in given heigth with given vertical speed.
<br />`EXAMPLES:`
<br />    

    // Spawn HE shell above "Arty1" marker position
    _shell = [ getMarkerPos "Arty1" ] call dzn_fnc_spawnShell;

    // Spawn smoke shell at Pos [1200,2200,0] with random 300m radius
    _shell = [ [1200,2200,0], "Smoke_82mm_AMOS_White", 300] call dzn_fnc_spawnShell;

***

#### dzn_fnc_setShellFlareEffectGlobal
`[@Shell, @FlareSettings, @IsMortar] call dzn_fnc_setShellFlareEffectGlobal`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Shell object`
<br />`1: ARRAY of settings	- (optional) List of flare settings (numbers) in format [@Radius, @Intensity, @IntensityDeviation]. Default: [400,25,10]`
<br />`2: BOOLEAN	- (optional) Is a mortar-caliber shell or howitzer (affects illumination star size). Default: true`
<br />`OUTPUT: NONE`
<br /><br />Executes Flare effect script for given shell on all clients.
<br />`EXAMPLES:`
<br />    

    // Default flare effect
    [_shell] call dzn_fnc_setShellFlareEffectGlobal;

    // High caliber flare: 800m radius, intensity 25 and 40% of intensity deviation, large flare star
    [_shell, [800, 25, 40], false] call dzn_fnc_setShellFlareEffectGlobal;
***

#### dzn_fnc_setShellFlareEffect
`[@Shell, @FlareSettings, @IsMortar] call dzn_fnc_setShellFlareEffecGlobal`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Shell object`
<br />`1: ARRAY of settings	- (optional) List of flare settings (numbers) in format [@Radius, @Intensity, @IntensityDeviation]. Default: [400,25,10]`
<br />`2: BOOLEAN	- (optional) Is a mortar-caliber shell or howitzer (affects illumination star size). Default: true`
<br />`OUTPUT: NONE`
<br /><br />Attach lightsource and flare star to object for given shell locally on client.

***

#### dzn_fnc_StartVirtualFiremission
`[@PositionSetting, @ShellClass, @Salvos, @RoundsPerSalvo, @TimeoutPerSalvo, @TimeoutPerRound, @StartCondition, @StopCondition] spawn dzn_fnc_StartVirtualFiremission`
<br /><br />`INPUT:`
<br />`0: TRIGGER or ARRAY	- Description of the target area. Can be TRIGGER or Array of TRIGGERS or ARRAY in format [@Pos3D, @Shape (can be "CIRCLE" or "LINE"), @Direction fron Pos3d, @Size].  Description of the target area. Can be TRIGGER or Array of TRIGGERS or ARRAY in format [@Pos3D, @Shape (can be "CIRCLE" or "LINE"), @Direction from Pos3d, @Size]. `
<br />`1: STRING	- Classname of the shells. E.g. "Sh_82mm_AMOS", "Smoke_82mm_AMOS_White", "Flare_82mm_AMOS_White"`
<br />`2: NUMBER	- Number of salvos to shoot. If negative (e.g. -5) - firemission will be looped until @StopCondition met.`
<br />`3: NUMBER	- (optional) Number of shots in each salvo. Total number of the rounds that will be spawned is Number of salovs * Number of shots in salvo (e.g. for 5 salvos 3 shots each - total is 15 rounds). Default: 3.`
<br />`4: NUMBER	- (optional) Timeout after each salvo. Default: 40.`
<br />`5: NUMBER	- (optional) Timeout after each shot in salvo. It will be slightly randomized (+- 2 seconds). Default: 0.`
<br />`6: CODE	- (optional) Condition to start the firemission. Firemission will be delayed until condition return TRUE. Default: { true }.`
<br />`7: CODE	- (optional) Condition to cancel the firemission in progress. Default: { false }.`
<br />`OUTPUT: NONE`
<br /><br />Plans and provide artillery firemission in given area by spawning shells (no artillery units needed).
<br />`EXAMPLES:`
<br />    

    // 5 HE salvos to area of the Trg1 
    [Trg1, "Sh_82mm_AMOS", 5] spawn dzn_fnc_StartVirtualFiremission;

    // HE firemission to area of the 3 triggers, looped til player is alive, 6 shots per salvo, 
    [[Trg1,Trg2,Trg3], "Sh_82mm_AMOS", -2, 6, 30, 0, { true }, { alive player }] spawn dzn_fnc_StartVirtualFiremission;

    // Smoke firemission in shape of line from marker "Arty1" to East, 500m wide, 3 salvos 6 shots each with 60 seconds timeout between salvos
    [[getMarkerPos "Arty1", "LINE", 90, 500], "Smoke_82mm_AMOS_White", 3, 6, 60, 0] spawn dzn_fnc_StartVirtualFiremission;