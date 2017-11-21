####Mash dough hook

The mash stirrer is a aluminum rod bent to a dough hook and connected to a low RPM 12V motor.
The motor is controlled by a power MOSFET, driven by an FTDI USB/UART chip, and the USB is connected
to the control computer.

The motor is a [geared high torque DC motor with 5RPM](http://www.amazon.com/gp/product/B00858TNN4/ref=oh_details_o05_s00_i00?ie=UTF8&psc=1),
that is stirring the mash all through the mash cycle. The "dough hook" made from a 6mm aluminum rod is connected
with a [coupler]([geared high torque DC motor with 5RPM](http://www.amazon.com/gp/product/B00858TNN4/ref=oh_details_o05_s00_i00?ie=UTF8&psc=1)).
![Mash stirrer](https://github.com/cloudymike/cloudymike.github.io/blob/master/pictures/IMG_1824.jpg?raw=true)

For the electronics, the basic idea is based on this article on 
[controlling high power loads with an Arduino](http://bildr.org/2012/03/rfp30n06le-arduino/).
Instead of using the Arduino it is connected to a FTDI breakout board, and the USB is then
connected to the control computer.

For the USB controller, a ftdi board, in this case [Sparkfun FTDI Breakout Board](http://www.amazon.com/OSEPP-Breakout-Board-Arduino-Compatible/dp/B007JBSSGQ).
The board is used in bitbang mode as described in this article [Introduction to FTDI bitbang mode](http://hackaday.com/2009/09/22/introduction-to-ftdi-bitbang-mode/)

![Mash stirrer controller, with ftdi daughter board](https://farm6.staticflickr.com/5479/14266431419_5a36b90165_n.jpg)

For more details on the design please see the [Upverter project page](https://upverter.com/cloudymike/fab5960a1dcd43eb/FTDI-with-stirrer-driver/)

The article [Introduction to FTDI bitbang mode](http://hackaday.com/2009/09/22/introduction-to-ftdi-bitbang-mode/)
has a small C-code example that is used to create the program to control the switch, see the directory coolerUSB.

The electronics is housed in a 1-gang electric box,
[1-Gang Universal Weatherproof Electrical Box](http://www.homedepot.com/p/Greenfield-1-Gang-Weatherproof-Electrical-Outlet-Box-with-Three-3-4-in-Holes-White-B33WS/202188675?MERCH=REC-_-product-4-_-100114047-_-202188675-_-N#.UpGLAZ5QC0w) was used.
In addition a 12V DC 1A power supply is used to drive the motor.

