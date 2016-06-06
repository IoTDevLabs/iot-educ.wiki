# IoT Dev Kit Templates

Three types depending on what kind of hardware you have.

## Raspberry Pi IoT Dev Kit

Note: There are several Raspberry Pi models that will work. At this time our recommended version is Model B+. One Raspberry Pi IoT Dev Kit is made up of quantity 1 of each component listed below. Multiply each component count by whatever number of dev kits you need, e.g. 3 dev kits would require 3 of each component.

* **Raspberry Pi Model B+ or Raspberry Pi 2**
* **Raspberry Pi Power Supply, 5VDC / 2A (2000mA), Micro USB**
* **8GB Micro SD Card for Raspberry Pi** (with or without NOOBS operating system loader installed)
* **Ethernet LAN cable** for connecting your Pi to an Internet-accessible LAN
* **GrovePi+ Starter Kit for Raspberry Pi**, which includes:
 * GrovePi+ Shield for Raspberry Pi
 * Grove - Buzzer
 * Grove - Sound Sensor
 * Grove - Temperature & Humidity Sensor
 * Grove - Light Sensor
 * Grove - Rotary Angle Encoder
 * Grove - Button
 * Grove - LED (red, green, blue)
 * Grove - Relay
 * Grove - LCD RGB Display, 16x2 line
 * Grove - Ultrasonic Ranger
 * Grove Cables

This is the bare minimum configuration. You would log into each Pi using either Telnet or ssh from another computer on the same network. You have to figure out what IP address is assigned to each Pi in your LAN network (e.g. via DHCP) and this can sometimes be tricky.

The Raspberry Pi can also be connected directly to an HDMI computer monitor and a USB keyboard. In this configuration you log into the Pi directly using the attached keyboard and monitor. It has the disadvantage that you need a separate keyboard and monitor for each Pi, but it is a simpler setup than logging in over the network.

A Linux operating needs to be installed and configured on the Pi before it will be usable. We usually use Raspbian.

## Intel Edison IoT Dev Kit

One Edison IoT Dev Kit is made up of quantity 1 of each component listed below. Multiply each component count by whatever number of dev kits you need, e.g. 3 dev kits would require 3 of each component.

* **Intel Edison Board**, which includes:
 * Edison board
 * Edison processor module
* **Grove Starter Kit Plus - Intel IoT Edition, Edison Edison**, which includes:
 * Plug Power Adapter
 * Micro SD card
 * Micro-USB cable
 * Ethernet LAN cable
 * USB-to-UART (FTDI) serial cable
 * Grove Base Shield
 * Grove - Buzzer
 * Grove - Button
 * Grove - LED (red, green, blue)
 * Grove - Sound Sensor
 * Grove - 3-Axis Digital Accelerometer (+/-1.5g)
 * Grove - Touch Sensor
 * Grove - Light Sensor
 * Grove - Temperature Sensor
 * Grove - LCD RGB Display, 16x2 line
 * Grove - Rotary Angle Sensor
 * Grove - Piezo Vibration Sensor
 * Gear Stepper Motor with Driver
 * Grove Cables

## Intel Galileo IoT Dev Kit

One Galileo IoT Dev Kit is made up of quantity 1 of each component listed below. Multiply each component count by whatever number of dev kits you need, e.g. 3 dev kits would require 3 of each component.

* **Intel Galileo Board Gen 2**, which includes:
 * Galileo Gen 2 board
 * Wall power supply
* **Grove - Starter Kit Plus - Intel IoT Edition**, which includes:
 * Micro SD card
 * Micro-USB cable
 * Ethernet LAN cable
 * USB-to-UART (FTDI) serial cable
 * Grove Shield for Galileo
 * Grove - Buzzer
 * Grove - Sound Sensor
 * Grove - Touch Sensor
 * Grove - Temperature Sensor
 * Grove - Light Sensor
 * Grove - Rotary Angle Encoder
 * Grove - Button
 * Grove - LED (red, green, blue)
 * Grove - Relay
 * Grove - LCD RGB Display, 16x2 line
 * Grove - Servo Motor
 * Grove Cables

## BeagleBone Black IoT Dev Kit

* BeagleBone Black (Rev C)
* BeagleBone Black Power Supply, 5VDC / 2A (2000mA), Round barrel connector
* Grove Cape for BeagleBone Series
* Grove sensors, actuators and cables (there is not currently a starter kit configuration for this)