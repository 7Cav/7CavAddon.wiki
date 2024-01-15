The gate function creates a automated open and close gate system without requirement of setting up triggers.

```cpp
/* Arguments:
 * 0: Object <OBJECT>
 * 1: Side <STRING> (Optional) (Default; WEST)
 * 2: Distance <STRING> (Optional) (Default; 30)
*/

["gate"] call cav_mission_fnc_gate;
["gate","WEST"] call cav_mission_fnc_gate;
["gate","WEST", 30] call cav_mission_fnc_gate;
```

The function is applied manually via Eden on the objects init.

## See also
- [[Mission Makers|Features#Mission-Makers]]
- [fnc_gate.sqf](https://github.com/7Cav/7CavAddon/blob/main/addons/mission/functions/fnc_gate.sqf) (Function)