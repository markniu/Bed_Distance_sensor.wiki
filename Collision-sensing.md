
 This feature requires the BDsensor firmware version(returned from the M102 S-1,not the hardware version on the sensor) is `V1.1b` or `V1.2b `and later, else you need to [flash the firmware](https://github.com/markniu/Bed_Distance_sensor/wiki) into BDsensor with external hardware tool like STlink.

### How does it work
* Homing: It can be triggered after the nozzle touch the bed while homing--->it will move slowly up until the nozzle just leave the bed--->then it will set this position as the 0 position of z axis. and also no need to calibrate the BDsensor before homing.

* Auto calibrate: It can find the 0 position itself while homing, so no need to calibrate the z_offset with paper, it can calibrate the BDsensor automatically after sending `M102 S-6` or `BDSENSOR_CALIBRATE`.


### How to activate 
1. Add `collision_homing` and `collision_calibrate` into section `[BDsensor]`. 
   
```
[BDsensor] 
...
collision_homing:0 
#  set it 1 to enable homing with nozzle collision sensing. disable it by setting 0.
collision_calibrate:0 
# set it 1 to enable auto calibrate BDsensor with nozzle collision sensing. disable it by setting 0.
# that means we do not need to manual move the nozzle on the bed and do paper test before sending calibrate command M102 S-6.
...
```
2. The sensitivity depends on the speed, the slower speed the higher sensitivity, so you need to adjust the speed of Z axis, the `homing_speed` and `second_homing_speed` should be in the range of 5 ~ 20 .

note, please increase the value of second_homing_speed if you want higher accuracy of homing probe.

if the speed is too high, it will damage your hotend or bed.

if the speed is too slow, it will be triggered in the air where the nozzle isn't touched the bed.

for example.
```
[stepper_z]
...
homing_speed: 10
second_homing_speed:10
...
```
3. The `z_hop` and `homing_retract_dist` should be >=8
```
[safe_z_home]
z_hop: 8 

[stepper_z]
homing_retract_dist:8
```



