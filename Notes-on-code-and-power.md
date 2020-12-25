# Power states

HIGH = there is voltage on pin

digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)

LOW = there is no voltage on pin

digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW

# Pins
Pin 1 & 2 used for comms with computer

Pin 2 used for LEDS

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