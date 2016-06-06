### Grove Sensor/Actuator Connection Points

| Socket | Type | Option 1 | Option 2 | Board Types |
| :--- | :--- | :--- | :--- | :--- |
| D2 | Digital | Buzzer | | Pi, Edison, Galileo |
| D3 | Digital | Button | | Pi, Edison, Galileo |
| D4 | Digital | Ranger | | Pi, Edison, Galileo |
| D5 | Digital | Relay | | Pi, Edison, Galileo |
| D6 | Digital | LED | | Pi, Edison, Galileo |
| D7 | Digital | DHT22 Temp/Humid | | Pi, Edison, Galileo |
| D8 | Digital | DHT11 Temp/Humid | | Pi, Edison, Galileo |
| A0 | Analog | Temperature | Moisture | Pi, Edison, Galileo |
| A1 | Analog | Light | Vibration | Pi, Edison, Galileo |
| A2 | Analog | Rotary | | Pi, Edison, Galileo |
| A3 | Analog | |  | Edison, Galileo |
| I2C | Bus | RGB-LCD | | Pi, Edison, Galileo |
| I2C | Bus | BMP180 Temp/Pressure | | Pi, Edison, Galileo |
| I2C | Bus | Digital Light | 3-Axis Digital Accelerometer | Pi, Edison, Galileo |
| I2C | Bus | | | Edison, Galileo |

### Notes

1. This is the standardized way we connect Grove sensor and actuator components that are used in the template programs. You can move components to different ports of the same type (digital, analog, I2C) as long as you also make the corresponding changes to the programs.
1. The I2C ports are interchangeable; any I2C socket can be used for any I2C component.