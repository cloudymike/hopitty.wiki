####Pumps with Phidget pump controller

In the current setup 4 pumps are used. All are small hotwater pumps: 
[High temperature(100'C) 1.85L/Min (29GPH) mini DC12V. Food grade](http://www.amazon.com/gp/product/B007XHZ25G/ref=oh_details_o07_s00_i00?ie=UTF8&psc=1)
Pump 1 is a cirulation pump, pumping the hotwater from the bottom of the water heater to 
the top to eliminate temperature gradients.

Pump 2 pumps the water from the water heater to the mash tun. This pump is used both for 
strike water and for sparging.

Pump 3 circulates the wort in the mash tun. Again, this will ensure more even temperature
in the mash tun as well as mixing up the mash. In addition it will filter the wort in the 
mash tun to help remove some of the grain bits. Yes, this will mean that some small
grain flakes will go through the pump but this does not seem to be a problem. 

Pump 4 is the worth pump pumping the wort from the mash tun to the boiler.

To control the pumps a USB 4-port relay is used. The controller board is the 
[1014_2 - PhidgetInterfaceKit 0/0/4](http://www.phidgets.com/products.php?category=9&product_id=1014_2)

A 12 V power supply is required to drive the pumps. It can be quite modest as the pumps only consumes 300mA
and only one pump is running at a time (software controlled).

The controller board is mounted in a 
[2-Gang Weatherproof Electrical Box](http://www.homedepot.com/p/Red-Dot-2-Gang-Universal-Weatherproof-Electrical-Box-S407E/100148917#.Ua7UzJ5QC0w).
The pumps are mounted on the outside of the same box.