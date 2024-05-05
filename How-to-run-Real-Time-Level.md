## Note: 

### 1. This feature only works with single Z motor printer , the BDsensor and z motor must be connected in the same MCU until now.

### 2. Install the sensor coil as close as possible to the nozzle in the X/Y axis.


## Funny Test First:
```
G28
BDSENSOR_SET REAL_TIME_HEIGHT=0.3
G1 Z0.2

```
Then Press the bed plate or the hotend with different pressure, you can see the z axis will move up and down automatically.

For marlin please use M102 S3 instead of BDSENSOR_SET REAL_TIME_HEIGHT=0.3

## For Klipper:
Edit the start gcode in your slicer:

Replace the `BED_MESH_CALIBRATE` with `BDSENSOR_SET REAL_TIME_HEIGHT=`xx under the G28

xx is the max z axis height that will do real time leveling automatically, here we just let this value the same as the first layer height in slicer setting.for example 0.3mm
```
G28
BDSENSOR_SET REAL_TIME_HEIGHT=0.3
```


## For Marlin:
https://github.com/markniu/Bed_Distance_sensor/wiki/Installing-Bed-Distance-Sensor#there-are-2-ways-to-do-auto-bed-leveling


