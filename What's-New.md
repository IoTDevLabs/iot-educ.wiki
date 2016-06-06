# What's New

## Wiki Pages

* Added [Grove Connections](https://github.com/IoTDevLabs/iot-educ/wiki/Grove-Connections) page that shows our standard ways of connecting Grove components to Raspberry Pi and Intel Edison/Galileo.
* Added [Step by Step: Raspberry Pi](https://github.com/IoTDevLabs/iot-educ/wiki/Step-by-Step:--Raspberry-Pi) page that walks you through the steps to get a brand new Raspberry Pi up and running.
* Added [Frequently Asked Questions (FAQ)](https://github.com/IoTDevLabs/iot-educ/wiki/Frequently-Asked-Questions-(FAQ)) page to answer questions we frequently hear.
* Added [Grove Sensor Matrix](https://github.com/IoTDevLabs/iot-educ/wiki/Grove-Sensor-Matrix) page where we're building up a more complete list of Grove sensors that can be connected to Raspberry Pi, BeagleBone, and Intel Galileo/Edison boards.

## Code

* Added [gpio-button-piland.py](https://github.com/IoTDevLabs/iot-educ/blob/master/rpi/gpio-button-piland.py) program that reads a button directly from the Raspberry Pi GPIO pin without using any Grove components.

## Pi Land

* Added incrementing button counter to the Grove Button Pi Land example program (iot-educ/rpi/grove-button-piland.py). Each time the button is pressed the button counter value in Pi Land is incremented by 1.
* [Pi Land](http://piland.socialdevices.io) now has an 'incr' operator that makes it easy to increment a data value by 1. This is handy for counting events. See the [API](http://piland.socialdevices.io/how) page for details.
* [Pi Land](http://piland.socialdevices.io) now has a Units attribute for each data slot. This allows you put the units label in a separate field.
* [Pi Land](http://piland.socialdevices.io) now has an extended read function that reads all the fields of a data slot and returns them in JSON format. This is useful for more complex programs that use the data.
* [Pi Land](http://piland.socialdevices.io) now has a "Download Data Snapshot in CSV Format" command in each data room. Whenever you click it, the contents of that room will be downloaded to your computer in CSV file format. CSV files can be opened and viewed in a spreadsheet program such as Excel or Google Sheets.
