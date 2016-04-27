Welcome to the Arduino-Home-Automation wiki!


the home automation is to control 3 three devices

1. 230 V AC lamp
2. A AC plug socket
3. 12 V DC fan


modes of operation

3 devices have manual  ON/OFF control
12 V DC fan has automatic mode ie manual and automatic
manual mode is to control with three different speed
automatic mode will run with temperature . more speed for more temperature


following commands are used for the control

L0 - light off
L1 - light on


P0- 3 pin plug off
P1- 3 pin plug on

M5- automatic fan mode
M0- manual mode fan off
M1- manual mode fan speed 1
M2- manual mode fan speed 2
M3- manual mode fan speed 3

* -end of string (delimiter )


eg to light on , plug off and automatic fan mode send

L1P0M5*
