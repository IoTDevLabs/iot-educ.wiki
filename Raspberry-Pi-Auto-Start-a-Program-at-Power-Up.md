### How To Set up Raspberry Pi to Automatically Run a Program When the Pi is Powered Up

There are several ways to do this and here we'll cover the simplest method.

### Steps

Log into the Pi through a keyboard or over the network using ssh.

Locate the program you want to automatically run at power-up. In this example we want to run the program file "cpu-temp-piland.py" when the Pi powers up. We need to find the full path name to the file. In this example the program is located under the iot-educ directory.

Issue these commands:

```
cd iot-educ/rpi
ls cpu-temp-piland.py
```

It displays the name of the file:

cpu-temp-piland.py

Issue this command:

```
pwd
```

It displays the directory where the file is located:

/home/pi/iot-educ/rpi

In this example the `cpu-temp-piland.py` file is located in the `/home/pi/iot-educ/rpi` directory, so the full path to the file would be the directory name followed by a slash and then the filename, like this:

/home/pi/iot-educ/rpi/cpu-temp-piland.py

Issue this command to change into the /etc directory:

```
cd /etc
```

Next you'll edit a file named "rc.local" located within the /etc directory. You can edit using the 'nano' editor. In this example we want to automatically run the program "/home/pi/iot-educ/rpi/cpu-temp-piland.py" whenever the Pi powers up.

Issue this command:

```
sudo nano rc.local
```

Use the arrow key to go lower in the file and type in the following lines directly above the `exit 0` line at the end. Be careful to add these lines exactly as shown, right above the `exit 0` line.

```
####################################################
# Automatically start the program named in MYFILE

MYFILE="/home/pi/iot-educ/rpi/cpu-temp-piland.py"

if [ -f $MYFILE ]; then
  python $MYFILE &
fi

####################################################
```

Before and after versions of the file look like below.

### /etc/rc.local file before changes:

```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

exit 0
```

### /etc/rc.local file after changes:

```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

####################################################
# Automatically start the program named in MYFILE

MYFILE="/home/pi/iot-educ/rpi/cpu-temp-piland.py"

if [ -f $MYFILE ]; then
  python $MYFILE &
fi

####################################################

exit 0
```

Now save the file and exit the editor.

Now when your Raspberry Pi boots up it should automatically start the /home/pi/iot-educ/cpu-temp-piland.py program.

To stop the Pi from automatically running the program, edit the /etc/rc.local file again and delete or comment out the lines you added. The comment character is `#` placed at the beginning of each line to be commented out. Be sure to save any changes you make to the file.

The main difference between this example and running your own program is that you will use your own program filename (including the full path) instead of the example. Follow the same steps to figure out the full path to your file and then use that in the MYFILE line in the /etc/rc.local file.

### Special Note

On some Raspberry Pies it has been found that you need to add a delay before starting your program. Do this by adding an additional statement `sleep 10` before the line that runs your $MYFILE program.

```
####################################################
# Automatically start the program named in MYFILE

MYFILE="/home/pi/iot-educ/rpi/cpu-temp-piland.py"

if [ -f $MYFILE ]; then
  sleep 10
  python $MYFILE &
fi

####################################################
```

