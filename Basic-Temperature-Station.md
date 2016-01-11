# Basic Temperature Station

This is a blueprint for building a Basic Temperature Station that measures temperature and humidity and publishes the data on the Internet. It uses a single sensor to measure temperature and humidity in the surrounding environment. The measurements are converted to desired units (e.g. Celsius or Fahrenheit) and are then written to a specific room and slot in the Pi Land data sharing site where it can be viewed in a web browser. The program runs in a loop that reads and writes the data continuously with a delay in between each iteration. You can modify your copy of the program to run at a different rate (e.g. every 30 seconds instead of every 2 seconds) or to write your data to a different Pi Land room or slot number.

## Hardware and Sensor Components Needed

*All quantities are 1 unless otherwise noted.*

* Raspberry Pi Model B+ or Raspberry Pi 2
* Raspberry Pi Power Supply, 5VDC / 2A (2000mA), Micro USB
* 8GB Micro SD Card for Raspberry Pi
* Ethernet LAN Cable
* [GrovePi+](http://www.seeedstudio.com/depot/GrovePi-p-2241.html)

* You can use either of these sensors to measure temperature and humidity. The difference is that the "Pro" version has higher accuracy:

    * [Grove Temperature & Humidity Sensor (DHT11)](http://www.seeedstudio.com/depot/Grove-TempHumi-Sensor-p-745.html) (including cable) - this unit has Blue color
    * [Grove Temperature & Humidity Sensor Pro (DHT22)](http://www.seeedstudio.com/depot/grove-temperaturehumidity-sensor-pro-p-838.html) (including cable) - this unit has White color

## Software Components Needed

* Raspbian Operating System plus updates
* IoT & Education RPI source code from GitHub repository

## Assembly Instructions

You will follow the detailed steps found in the [Step by Step: Raspberry Pi](https://github.com/IoTDevLabs/iot-educ/wiki/Step-by-Step:--Raspberry-Pi) wiki page.

* Perform steps 1-6.
* Skip steps 7 & 8.
* Perform steps 9-12.
* Skip steps 13 & 14.
* If you have the blue colored DHT11 sensor perform step 15.
* Otherwise if you have the white colored DHT22 perform step 16.

## Software Instructions

Each time you run the 'grove-dht11-piland.py' (described in step 15) or 'grove-dht22-piland.py' (described in step 16) program it will continuously read the temperature and humidity data and write it to the Pi Land room where you can view the data.

You can modify your copy of the software programs to change the Pi Land room and slot numbers where the data is written to Pi Land on the Internet.

## Testing

To test your sensor, perform the following:

1. Complete the Assembly Instructions above.
1. Run your Python program on the Pi.
1. View your data room in the Pi Land room you are using.
1. Blow on the sensor and verify that the temperature and humidity values in the Pi Land room increase.
1. Stop blowing on the sensor and the temperature and humidity values should eventually decrease back to where they started.
