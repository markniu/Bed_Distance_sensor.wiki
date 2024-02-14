
 This feature require the firmware version of BDsensor are `v1.1b` or `v1.2b `and later, else you need to [flash the firmware](https://github.com/markniu/Bed_Distance_sensor/wiki) into BDsensor with external hardware tool like STlink.

### How does it work
* Homing: It can be triggered after the nozzle touch the bed while homing--->then move slowly up until the nozzle just leave the bed--->then set this position as the 0 position of z axis. No need to calibrate the BDsensor before homing.

* Auto calibrate: It can find the 0 position itself,so no need to calibrate the z_offset with paper, it can also calibrate the BDsensor automatically.just send `M102 S-6` or `BDSENSOR_CALIBRATE` to calibrate the BDsensor


### How to enable
1. Adding `collision_homing:1` into section `[BDsensor]`. 

let it 1 to enable collision sensing while homing or z_tilt probe; 0 or comment out `collision_homing` will disable this feature.

```
[BDsensor] 
...
collision_homing:1 
...
```
2. Make sure the `second_homing_speed` in `[stepper_z]` >= 1, because the sensitivity depends on the speed, the slower speed the higher sensitivity.
```
[stepper_z]
...
second_homing_speed: 1.5 # this value must >= 1
...
```
