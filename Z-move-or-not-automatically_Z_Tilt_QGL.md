
### This klipper Macro is for the Z_tilt and QGL.

It will do z tilt or QGL with the z axis up/down first like normal probe sensor. 
becasue many bed may be much warp at first.

then run z tilt or QGL with no z move up/down that can do fast probe and save your time.

Here is a macro example for Z Tilt, need to update the python code of BDsensor
```
[gcode_macro Z_TILT_ADJUST]
rename_existing: _Z_TILT_ADJUST
description:
gcode:
    #run z tilt with z move up and down if you plate is much warp
    BDSENSOR_SET QGL_TILT_PROBE=1 #set this 1 to enable z axis up and down
    _Z_TILT_ADJUST horizontal_move_z=5 retry_tolerance=1
    G28 Z0
    #run z tilt with no z move up and down
    BDSENSOR_SET QGL_TILT_PROBE=0 #set this 0 disable z axis up and down
    _Z_TILT_ADJUST horizontal_move_z=1 retry_tolerance=0.03
    G28 Z0
```

