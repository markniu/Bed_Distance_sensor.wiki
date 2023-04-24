

Depends on the LCD which support gcode [M117](https://marlinfw.org/docs/gcode/M117.html)(Set the status line message on the LCD) for example LCD12864,some color Dwin screen like Ender3V2S

This following code has been pulled the marlin, https://github.com/MarlinFirmware/Marlin/pull/25616


### 1. Edit Marlin\src\feature\bedlevel\bdl\bdl.cpp
We need to add several source code lines about M117 under the line `endstops.bdp_state_update(z_sensor <= 0.01f);` in the file `Marlin\src\feature\bedlevel\bdl\bdl.cpp`

before adding

```    
      old_cur_z = cur_z;
      old_buf_z = current_position.z;
      endstops.bdp_state_update(z_sensor <= 0.01f);
      //endstops.update();
    }
    else
      stepper.set_directions();
```

after adding
``` 
      old_cur_z = cur_z;
      old_buf_z = current_position.z;
      endstops.bdp_state_update(z_sensor <= 0.01f);
      //endstops.update();
      
#if 1      
      // enquen M117 for display BD sensor value
      char tmp_1[50]={0};
      sprintf_P(tmp_1,  PSTR("M117 BD sensor Z:%d.%02dmm"), (int)z_sensor,(int)((int)(z_sensor*100)%100));
      parser.parse(tmp_1);
      gcode.process_parsed_command();
#endif

    }
    else
      stepper.set_directions();
```

### 2. Edit Marlin/src/gcode/gcode.cpp
Before:

`case 117: TERN_(HAS_STATUS_MESSAGE, M117()); break;         // M117: Set LCD message text, if possible`

After:

`case 117: TERN_(HAS_STATUS_MESSAGE, M117()); return;         // M117: Set LCD message text, if possible`

Above code was not committed to marlin official successful at first time. so just add it here.
