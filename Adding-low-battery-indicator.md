I noticed for the temp sensor it will give incorrect high values when the battery voltage is low. 

Convoluted way to add some code to indicate with an LED that the battery is low. 

https://forum.arduino.cc/index.php?topic=38119.msg282514#msg282514
1. determine internal reference voltage
 - added capacitor to AREF and GND on breadboard
 - use voltmeter to measure across capacitor