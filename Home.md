Welcome to the sunrise wiki!  

# Hardware  
## Teensy  
https://www.pjrc.com/teensy/  
## APA-102  
https://www.adafruit.com/products/2239    
1+ 5V wall wart  
Capacitor: 1000 μF, 6.3V or higher (across + and - of LED strip)  
Resistor: 300-500 Ohm (on data)  
1+ NeoPixel strip(s)  

##Arduino
##Input  
* 4+ buttons (15+ settings)  
* 1 slider/potentiometer/other analog input device  
  * knob with “off” setting?  
  * servo?  
  * linear actuator?  
  * string pot?  
##frame  
reflective surface  
diffuser  



# Software  
* debounce buttons
* debounce knob/slider if needed (potentiometer?)
* brightness
  * 0% - 100%
    * set by knob/slider
    * exactly as easy as i expected:
      * http://www.toptechboy.com/arduino/lesson-11-arduino-circuit-to-dim-led-with-potentiometer/  
* Startup  
  * on power-up  
    * Setting 0001  
    * at brightness per knob  
    * alternate option:  
      * power on to button pressed  
      * press button for setting you’re on, to turn off?  
      * auto brightness to 25%, then rotary encoder per:  
        * http://playground.arduino.cc/Main/RotaryEncoders  
        * https://learn.adafruit.com/analog-feedback-servos/servos-as-input-devices  

* Color Temperature conversion
  * http://www.tannerhelland.com/4435/convert-temperature-rgb-algorithm-code/
* Crossfade
  * http://www.arduino.cc/en/Tutorial/ColorCrossfader


## Power On/Off  
Fade on, off. Remember last setting?  
## Mode Select  
knob? keypad?   
### Candle Flicker  
* Setting 0100  
* match flame - 1700 K  
* candlelight/sunrise - 1850 K  
* flicker   
  * random locations  
  * random brightnesses  

### Sunrise Alarm  
* Setting 1000  
  * press to fade lights  
    * sunset to black over 15 seconds 
  * at alarm time-dt  
    * slow fade  
      * black  
      * through 1850  
      * to 5000  
    * dt=10 minutes  
* clock time? ideas:  
  * http://lifehacker.com/build-an-internet-connected-alarm-clock-with-an-arduino-1622248126  
  * http://www.instructables.com/id/Arduino-alarm-clock/  

### Medium White  
Setting 0010  
daylight  
horizon - 5000 K  
overcast - 6500 K  

### Cool White  
Setting 0110  
clear blue poleward sky  
15000 - 27000 K  

### Warm White  
Setting 0001  
“incandescent”  
2700-3300 K  
set all  
color:  
brightness:  
### Rainbow Fade  
### SciFi Alert  
Setting 0111  
“SciFi alert 1”  
3 seconds @ warm white  
1 second faded chase  
regions of 6 LEDs  
1 LED at a time  
violet?  
### Breathe  
Setting 0011  
breathing?  
slow fade  
3000 K to 4150 K, and back  
across 2 seconds?  




