# Power states

HIGH = there is voltage on pin

digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)

LOW = there is no voltage on pin

digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW

# Pins
Pin 1 & 2 used for comms with computer

Pin >2 used for LEDS

# To change sketch to be run (from VSCode)
You have to tell VS Code which sketch to upload. 

At the bottom of the window look for the thin blue info bar that contains 'programming language, board type, com# etc'

This will show you what sketch file is selected i.e. Blink.ino
1. click on the file name
2. search bar opens at top of window
3. type in name of file including type i.e. spaceship.ino
4. select file // filename should change in info bar
5. hit upload, VSC will reopen search bar and suggest file including path
6. select and hit upload again

# Must have sketches in separate directories
If more than one sketch is in the same directory i.e. Starter_Kit_Projects, then when you upload it will give error 'Exit with code=1'

This is because it is using the void setup and loop from the previous sketch and won't compile properly. 

# Using Serial Monitor
Open the Serial Monitor using either the blue info bar>power connector icon, or in the drop down menu choose 'Serial Monitor'

In the blue bar look for and click on 'Baud Rate', change to 9600 (default is 19200)

Sensor values should now be printed to the 'output' console