The brew setup uses a cooler mashtun, a hotwater tun and a boiler. Liquid is transferred between containers using pumps.

All controllers and sensors are USB controlled. All USB devices have source code support. The script SETUP will pull down the code if it is not included in the repo.
* [Water Heater](https://github.com/cloudymike/hopitty/wiki/Water-Heater)
* Termometer
* Pumps, mash, wort, hot water, cirulation
* Volume sensor, ie. the mash tun scale

This can be organized in differnt ways. 

By brewing unit
* Water heater
* Mash tun
* Boiler

#### Appliances
Appliances includes a controller and a sensor working together. As example the hot water tun water heater consists of an X10 controller water heat element and a GoIO USB thermometer. The appliance is set with a target temperature and will manage the heater element to ensure that hot water tun has reached the right water temperature. Note that the same controller and sensors could be used by multiple appliances.

* Water Heater
* Hot Water Pump
* Wort Pump
* Boiler
* Hop dispenser

By controller and sensors

Controllers
* X10 switch
* Phidget pump controller
* Polulo dispenser controller

Sensors
* GoIO thermometer
* DigiScale USB scale
* Timer (though not strictly a sensor)
