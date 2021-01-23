I noticed for the temp sensor it will give incorrect high values when the battery voltage is low. 

Convoluted way to add some code to indicate with an LED that the battery is low. 

https://forum.arduino.cc/index.php?topic=38119.msg282514#msg282514
see link for code
1. determine internal reference voltage
 - added capacitor to AREF and GND on breadboard
 - use voltmeter to measure across capacitor
 - Reading for Funduino, 1.06V
2. measure USB voltage
 - move capacitor to breadboard, add wire from +ve to capacitor rail
 - add wire from AREF to +ve
 - add reading from above
 - use serial monitor to get value, 500
3. added the following to turn on the LED

```
   const long InternalReferenceVoltage = 1060L;  // <<<<<<<<<< Change this to the reading from your internal voltage reference
   
   // determine if voltage is low, turn on Blue LED
   float value = (((InternalReferenceVoltage * 1024L) / analogRead(0)) + 5L) / 10L;
   if (value < 600) {
               digitalWrite(5, HIGH);
    }
    else {
               digitalWrite(5, LOW);
    }
```