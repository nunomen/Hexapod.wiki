# New Arduino and Hexapod
To connect the raspberry pi to a new hexapod, it is necessary to create a new udev rule for the Arduino.
Type the following commands to 

`$ udevadm info -a -n /dev/ttyUSB1 | grep '{serial}' `

`$ udevadm info -a -n /dev/ttyUSB1 | grep '{idVendor}' `

`$ udevadm info -a -n /dev/ttyUSB1 | grep '{idProduct}' `

Copy the values to a new file in /etc/udev/rules.d/arduino.rules in the following format:

`SUBSYSTEM=="tty", ATTRS{idVendor}=="XXXX", ATTRS{idProduct}=="XXXX", ATTRS{serial}=="XXXXXX", SYMLINK+="arduino"`

Replace XXX strings with the previously obtained values.
