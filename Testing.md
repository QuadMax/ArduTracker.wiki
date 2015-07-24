The system has got some indicators, which allow you to see if your system runs correctly.

# GPS
Often, GPS has got a tiny led which indicates the recieve of a GPS string.
Make sure your GPS runs at least with 2Hz, better 5Hz (tested).

# Sending Arduino

###Blinking led
An error occured. Either the Arduino gets no signal from the GPS or the GPS is to slow.
Make sure your GPS puts out 5Hz, which could be easily changed with a u-blox software. Double check all connectors. Be aware that a cold GPS start could take up to 2 minutes. Often your GPS has got a tiny battery to safe the last important things to make a much faster start (often under 5 sec!). So check the battery. 

###Led is on
Your sending system should work fine. If you have no oszilloscope you could use a voltmeter to determine that the Arduino´s Output is busy.



