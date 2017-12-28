## Background
I've started this project wanting to use some arcade buttons that I had lying around but the sheer estimated size of the timer was too big to fit on my kitchen bench. I've therefore scaled it down to a more suitable form factor, and that is why this is the documentation for the "Mini" model.

This is my first electronics project and I haven't been soldering much at all since high school, and I opted to only use through whole components. That had some implications where the part I selected are not the most modern, and are not as energy efficient as I would like. As a matter of fact, trying to be smart about energy usage have been the most challenging and fun part of the project. 



## From breadboard to completed product

## Trial and errors

These are a couple of eye openers that I had to discover for myself while working on this project.

### Using breadboard for prototyping

Breadboards are not created equal, and some of the cheap ones I bought fooled me multiple times by having bad connections on some of the pins. 

### Multiplexing 7 segment displays using Arduino IO

* I tried the feature rich 7-segment display controller library [SevSeg](https://github.com/DeanIsMe/SevSeg), but it resulted in visible flickering
* Tried to write an optimized driver logic, but a faster implementation resulted in ghosting instead of flickering. 

Until...

* A noob moment when I realized that even if we talk about digital logic, transition between the two states are not immediate. Instead of having a clean implementation that:
  1. Select next digit by disabling current and enabling next
  2. Enable and disable segments representing that digit
  3. Goto 1
I of course had to enable the segments after the previous segment was disabled but before the next one was enabled.

Here are two screenshots from my oscilloscope illustrating the issue. This is using a common diode (led low to enable) 4 digit 7 segment led, with the the two first digit selectors on channel 1 and 2 and the two first led segments on channel 3 and 4.

Example with ghosting shows that I enable digit 2 (cyan) before turning off segment 2 (blue):
![Visible ghosting](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/issue-display-ghosting.png)
This is however how it has to be done by first disable digit 1, then turn the correct led segments on, and then enable digit 2:
![No ghosting](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/issue-display-no-ghosting.png)


Even without ghosting, I knew that using Arduino IO to drive the 4 digit 7 segment display was not the best option, and opted to use the MAX7219. That freed up a lot of IOs and I could run my project on an ATTiny85 :)


### Power consumption

As stated earlier, the older through hole parts are not as energy efficient as their modern counterparts. I did consider using 4 AA batteries or a 9V battery and a 5V power regulator instead of going for 2 AA and a boost converter. The latter option was however more challenging and the main goal of this project is to learn more about electronics so that is why I chose that option.

The ATTiny has a sleep mode and both input buttons are capable of waking it up from sleep. The inputs are connected to pin A2 and both buttons need voltage dividers of above 2.5 V to be able to trigger the wake interrupt. The display driver also has a sleep mode, but it basically just turns of all of the leds. The chip is still active and preserve the state of the digits. I don't need this and used the fact that the load pin is normally high to power the display driver using  a transistor. Adding a 10uF capacitor seems to do the trick when load pin is pulled low while refreshing the display. This interfered with programming the chip, and I added a jumper to disconnect this use of the load pin while still being able to power the display from VCC. 

Disclaimer: I'm writing this one week after completing the project, and I'm not sure about how energy efficient the design really is. I may have to revisit it in a few months after using it on a day to day basis and possibly after connecting it to a data logger to measure power consumption while in use and sleep. 
