### Error:Probe triggered prior to movement:
solution: increase the sample_retract_dist to 5mm

### mcu 'mcu': Unknown command: I2C_BD_send or mcu 'mcu': Unknown command: Z_Move_Live
solution: this error is from the firmware of mcu, please compile and flash the new firmware into the mcu
```
cd ~/klipper/
make menuconfig
~/Bed_Distance_sensor/klipper/install_BDsensor.sh
make flash
```
please make sure there is `BD_sensor.o` on there while `make `, else run again `~/Bed_Distance_sensor/klipper/install_BDsensor.sh`