### Unknown pin chip name 'probe'
Check if there is a file `BDsensor.py` in the `~/klipper/klippy/extras/` and `BD_sensor.c` in the `~/klipper/klippy/src/`, if not please install again by running `~/Bed_Distance_sensor/klipper/install_BDsensor.sh`

### Error:Probe triggered prior to movement
Increase the sample_retract_dist to 5mm

homing_retract_dist:5 in section[stepper_z]


### mcu 'mcu': Unknown command: I2C_BD_send or mcu 'mcu': Unknown command: Z_Move_Live
This error is from the firmware of mcu, need to compile and flash the new firmware into the mcu
```
cd ~/klipper/
make menuconfig
~/Bed_Distance_sensor/klipper/install_BDsensor.sh
make
make flash
```
Make sure there is `BD_sensor.o` on there while `make `, else run again `~/Bed_Distance_sensor/klipper/install_BDsensor.sh`
and note `make flash` is the command to flash the firmware into the mcu, this command is different for different board. 