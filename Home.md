Duty Cycling

For many applications, the improved performance at low data rates may not be required. For these applications, the ADS1113/4/5 support duty cycling that can yield significant power savings by periodically requesting high data rate readings at an effectively lower data rate. For example, an ADS1113/4/5 in power-down mode with a data rate set to 860SPS could be operated by a microcontroller that instructs a single-shot conversion every 125ms (8SPS). Because a conversion at 860SPS only requires about 1.2ms, the ADS1113/4/5 enter power-down mode for the remaining 123.8ms. In this configuration, the ADS1113/4/5 consume about 1/100th the power of the ADS1113/4/5 operated in continuous conversion mode. The rate of duty cycling is completely arbitrary and is defined by the master controller. The ADS1113/4/5 offer lower data rates that do not implement duty cycling and offer improved noise performance if it is needed.  

I2c address selection 

The ADS1113/4/5 have one address pin, ADDR, that sets the I2c Address. This pin can be connected to This pin can be connected to ground, VDD, SDA, or SCL, allowing four addresses to be selected . 
You can select the desired address in ADS1115Sensor's constructor: 
adc = new ADS1115Sensor(AdcAddress.GND);   
Rcommended to clamp the signal with external Schottky diodes
To prevent the ESD diodes from turning on, the absolute voltage on any input ust stay within the following range: GND – 0.3V < AINx < VDD + 0.3V 
when measuring single-ended inputs the negative range of the output codes are not used 