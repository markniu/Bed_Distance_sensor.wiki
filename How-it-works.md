## Timing Diagrams:

![](https://raw.githubusercontent.com/markniu/Bed_Distance_sensor/main/doc/images/0220517153950.png) 

**DATA DO**: data output,10bit,range: 0 to 1023,1 represent 0.01mm.

**DATA  DI**: data input,10bit,range: 0 to 1023, 0 to 100 represent 0.1mm to 10mm for calibration, others for command for example:
```
#define CMD_READ_VERSION  1016               // read sensor version
#define CMD_START_READ_CALIBRATE_DATA   1017 // start reading raw calibration data
#define CMD_END_READ_CALIBRATE_DATA   1018   // finish reading raw calibration data     
#define CMD_START_CALIBRATE 1019             // start calibration
#define CMD_END_CALIBRATE 1021               // finish calibration
#define CMD_DISTANCD_RAWDATA_TYPE 1020       // switch output distance data type to raw data, default is mm (1 represent 0.01mm)

```





Just for understanding how the code works.

### Arduino Testing code:
here is the arduino testing code,it's very simple, you can read the distance data from BDsensor after init the communication port.

```
void setup() {
  delay(500);
  // init the communication port.
  BD_SENSOR_I2C.i2c_init(I2C_BED_SDA,I2C_BED_SCL,0x3C,10);
  Serial.begin(115200);
}

void loop() {
    unsigned short read_data=0;
    //read distance from BDsensor
    read_data=BD_SENSOR_I2C.BD_i2c_read();    
    if(BD_SENSOR_I2C.BD_Check_OddEven(read_data)==0)
      printf("Data Check error!\n");
    else
    {
      Distance=(read_data&0x3ff)/100.0;
      //display the Distance
      sprintf(tmp_1,"Distance:%.2f mm\n",Distance);
      printf(tmp_1);
    }
    delay(100);
}
```