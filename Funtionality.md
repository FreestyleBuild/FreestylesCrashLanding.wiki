## Initialization and Scope
The scripts used to create the crash landing effects are applied to all objects which inherit from the "Helicopter" or "Plane" base classes after their initialization. Only the subclass "ParachuteBase" is excluded.

For this purpose the `FSCL_setup.sqf` file is compiled and then used as `FSCL_fnc_setup`.

It adds those variables and eventhandler to the object:
* `FSCL_state`, float variable used to save received damage
* `FSCL_effects`, boolean variable used to indicate the activation of different effects
* "HandleDamage" Event Handler, which calls the FSCL_fnc_handleCrashDamage function

## Damage Handling
Upon receiving damage it is first checked wether the aircraft would be destroyed. As long as the structural damage (displayed as HULL in-game) remains below the threshold defined by `FSCL_damageTreshold` all damage is applied as usual. Once the damage threshold is reached all access structural damage is saved in the `FSCL_state` variable for the aircraft. Once `FSCL_state `reaches the threshold defined by `FSCL_stateThreshold` the aircraft receives structural damage again and is destroyed.

Once the first damage threshold is passed additional effects are triggered, this includes visual particle effects and settings the vehicle captive.

Damage Handling is done via the `FSCL_handleCrashDamage.sqf` file which is compiled as the functions `FSCL_fnc_handleCrashDamage`.

It performs following actions:
* if lethal damage would be applied to the structure
  * increase `FSCL_state` instead
  * set `FSCL_effects` to true
  * if `FSCL_captiveSystem` is true spawn `FSCL_fnc_activateCaptive`
  * spawn `FSCL_fnc_resetDamage`
  * remote execute `FSCL_fnc_effects`  
* if damage is not lethal or directed at hit points other then structural, apply damage as usual