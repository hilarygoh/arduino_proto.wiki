# Power states

HIGH = there is voltage on pin
digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)

LOW = there is no voltage on pin
digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW

# Pins
Pin 1 & 2 used for comms with computer

Pin 2 used for LEDS

# Run new code from VS output window
You have to tell VS Code which sketch to upload. 
At the bottom of the window look for the thin blue info bar that contains 'programming language, board type, com# etc'
This will show you what sketch file is selected i.e. Blink.ino