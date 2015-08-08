## What you need
* A NMEA GPS
* Arduino Uno
* 2x Arduino Pro Mini
* Magnetic sensor      (optional)
* Display              (optional)
* 2x 180° Servo
* PCB
* some resistors*
* some capacitor*

*depends on your system
## Preparing
During wait time for your components, we could already start collecting some information which we will need later on.
These are:
* What is your magnetic declination? search yours [here.](http://www.magnetic-declination.com/)
* Which Voltage need your Transmitter at audio channel?

After you found out what your Transmitter need, go [here](http://www.sengpielaudio.com/Rechner-spannungsteiler.htm) and calculate your resistors. Start with R (L) = 10kOhm and R (1) = 30kOhm. Only make changes on R (2)! This is important to bring the data signal down from the Arduino´s 5Vpp to the level your transmitter needs.

**Do not use a higher voltage than your transmitter could handle! Everything above will destroy your transmitter.**

Make sure your GPS gives out at least 2Hz, better 5hz. This could be easily changed with a free software from u-blox.

## Building
First start building your Case with the hinge. It is not important which design you are using, as long the hinge works properly.
Because there is not one design which works best, there is no ultimate design. But to have an idea how to build your station, you can find two designs under Hardware / Designs of this Github page.

After finishing the case, start to install all electronic components, exept the Arduino and the compass.
Time to heat up your soldering iron.

Wire up display and compass and install the components in your box.
Your compass should be installed as far away as possibly from all other components.
This avoids that the compass measures the fields from your components instead of the earth´s field.

Now solder your PCB and the part wich comes on your plane / copter. For this, take an Arduino Pro Mini and solder the components like on the picture transmitter.png under wiring diagrams.