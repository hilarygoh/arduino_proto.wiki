# run from terminal or bash script
sudo ./led-image-viewer -f --led-gpio-mapping=adafruit-hat-pwm --led-gpio-mapping=adafruit-hat --led-brightness=20 --led-pwm-lsb-nanoseconds=300  --led-pwm-bits=7 ~/Pictures/32_32_gif.gif 


* recommended brightness = 30
* nano sec = 300
* PWM bits = 7


./led-image-viewer  -f 

--led-gpio-mapping=adafruit-hat-pwm 

--led-gpio-mapping=adafruit-hat 

--led-brightness=30  

--led-pwm-lsb-nanoseconds=500  

--led-pwm-bits=6 

~/Pictures/320_day_lava.gif 
