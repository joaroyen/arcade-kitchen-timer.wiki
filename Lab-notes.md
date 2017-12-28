## Background
I've started this project wanting to use some arcade buttons that I had lying around but the sheer estimated size of the timer was too big to fit on my kitchen bench. I've therefore scaled it down to a more suitable form factor, and that is why this is the documentation for the "Mini" model.

This is my first electronics project and I haven't been soldering much at all since high school, and I opted to only use through whole components. That had some implications where the part I selected are not the most modern, and are not as energy efficient as I would like. As a matter of fact, trying to be smart about energy usage have been the most challenging and fun part of the project. 



## From breadboard to completed product

## Trial and errors

These are a couple of eye openers that I had to discover for myself while working on this project.

### Multiplexing display

### Power consumption

As stated earlier, the older through hole parts are not as energy efficient as their modern counterparts. I did consider using 4 AA batteries or a 9V battery and a 5V power regulator instead of going for 2 AA and a boost converter. The latter option was however more challenging and the main goal of this project is to learn more about electronics so that is why I chose that option.

The ATTiny has a sleep mode and both input buttons are capable of waking it up from sleep. The inputs are connected to pin A2 and both buttons need voltage dividers of above 2.5 V to be able to trigger the wake interrupt. The display driver also has a sleep mode, but it basically just turns of all of the leds. The chip is still active and preserve the state of the digits. I don't need this and used the fact that the load pin is normally high to power the display driver using  a transistor. Adding a 10uF capacitor seems to do the trick when load pin is pulled low while refreshing the display. This interfered with programming the chip, and I added a jumper to disconnect this use of the load pin while still being able to power the display from VCC. 

Disclaimer: I'm writing this one week after completing the project, and I'm not sure about how energy efficient the design really is. I may have to revisit it in a few months after using it on a day to day basis and possibly after connecting it to a data logger to measure power consumption while in use and sleep. 
