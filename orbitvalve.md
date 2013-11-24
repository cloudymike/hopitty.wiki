####Garden water valve as cooling water controller

The Orbit water controller is an inexpensive garden water valve for, that could be found in 
many hardware stores, includedin Home Depot.

The specific valve used is the Orbit 27987 Water Valve. It uses a short + or - 24 volt pulse to turn off 
or turn on the valve.

A project using this switch for a [ bird bath ](http://carnationsoftware.com/water_Timer_Controller/WaterTimerController.html)
is used as a starting point. Instead of controlling the relay with a timer, we need to add a 
USB controller.

For the USB controller, a ftdi board, in this case [OSEPP FTDI Breakout Board](http://www.amazon.com/OSEPP-Breakout-Board-Arduino-Compatible/dp/B007JBSSGQ).
The board is used in bitbang mode as described in this article [Introduction to FTDI bitbang mode](http://hackaday.com/2009/09/22/introduction-to-ftdi-bitbang-mode/)

Unfortunately the output current from the ftdi board is a little too weak to drive the realy so 
a single transistor stage is required too boost the current. An NPN transistor with collector connected to relay and base to ftdi board and emitter to 
ground worked great.

For a more details see the [schematic page](https://upverter.com/cloudymike/36ed45baf14c46f8/USBwatervalve/)

The article [Introduction to FTDI bitbang mode](http://hackaday.com/2009/09/22/introduction-to-ftdi-bitbang-mode/)
has a small C-code example that is used to create the program to control the switch, see the directory coolerUSB.

The electronics fits nicely in a 2-gang electric box, a [Red Dot 2-Gang Universal Weatherproof Electrical Box](http://www.homedepot.com/p/Red-Dot-2-Gang-Universal-Weatherproof-Electrical-Box-S407E/100148917#.Ua7UzJ5QC0w) was used.

