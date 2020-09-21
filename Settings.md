There are currently 3 customizable settings in the mod.

### Hull damage aircraft can receive (in %)
The threshold for structural damage after which crash landing effects are activated. Describes HULL condition in percent, where 0% equals no damage and 100% means destruction.
* from 0 to 99, default 99
* saved as `FSCL_damageThreshold`

### Excess damage aircraft can withstand
The threshold for the damage saved in the `FSCL_state` variable. Aircraft can take this times its normal hull durability as extra damage. Low values make it difficult to land the aircraft as collisions deal massive damage to the structure, high value make it difficult to destroy the aircraft by conventional means.
* from 1 to 100, default 10
* saved as `FSCL_stateThreshold`

### Captive System and AI-Anti-Bailing
Wether the Captive System and AI-Anti-Bailing measurements should be used. When deactivated AI will eject from crashing helicopter mid air and enemies will continue to fire on the aircraft.
* checkbox, activated if checked, active by default
* saved as `FSCL_captiveSystem`