
 This feature requires the BDsensor firmware version(returned from the M102 S-1,not the hardware version on the sensor) is `V1.1b` or `V1.2b `and later, else you need to [flash the firmware](https://github.com/markniu/Bed_Distance_sensor/wiki) into BDsensor with external hardware tool like STlink.

### How does it work
* Homing: It can be triggered after the nozzle touch the bed while homing--->it will move slowly up until the nozzle just leave the bed--->then it will set this position as the 0 position of z axis. and also no need to calibrate the BDsensor before homing.

* Auto calibrate: It can find the 0 position itself while homing, so no need to calibrate the z_offset with paper, it can also calibrate the BDsensor automatically.just send `M102 S-6` or `BDSENSOR_CALIBRATE` to calibrate the BDsensor


### How to enable
1. Adding `collision_homing:1` into section `[BDsensor]`. 

let it 1 to enable collision sensing while homing; 0 or comment out will disable this feature.

```
[BDsensor] 
...
collision_homing:0 
#  set it 1 to enable homing with nozzle collision sensing.
collision_calibrate:0 
# set it 1 to enable auto calibrate BDsensor with nozzle collision sensing.
# that means we do not need to manual move the nozzle on the bed and do paper test before sending calibrate command M102 S-6.
...
```
2. The sensitivity depends on the speed, the slower speed the higher sensitivity,so you need to adjust the speed of z axis, for example.
```
[stepper_z]
...
homing_speed: 6
second_homing_speed:3
...
```
