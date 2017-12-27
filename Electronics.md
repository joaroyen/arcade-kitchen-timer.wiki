Learning electronics was my main motivation for starting this project. And even as basic as this circuit is, I had fun getting the boost converter to work and save a bit of standby power by cutting power to the display by leveraging the fact that the load pin is high most of the time when the display is in use. This don't work while programming the chip, and I had to add a jumper that must be moved from JP_RUN to JP_PROG when the ATTiny programmer is connected.

I've used free makers edition of Autodesk Eagle to design the circuit and the [Eagle files are available here](https://github.com/joaroyen/arcade-kitchen-timer/tree/master/electronics).

![Mini schematic](https://github.com/joaroyen/arcade-kitchen-timer/raw/master/docs/img/Mini_Electronics_Schematic.png)
([Open in full screen](https://raw.githubusercontent.com/joaroyen/arcade-kitchen-timer/master/docs/img/Mini_Electronics_Schematic.png))

Please keep in mind that this is a noob's first attempt at designing and building an electronic circuit, and there are probably still some issues in this design (ie. the footprint of C2 is a bit too small, and I would like to have a bit more clearance around the MAX756 and ATTiny85 chips).

I've switched around some of the connections between the display controller and the display do to make routing easier. This is compensated in software to light the correct segments for each digit.

Here is the 2-layer PCB with through-hole components:
![Mini PCB](https://github.com/joaroyen/arcade-kitchen-timer/raw/master/docs/img/Mini_Electronics_Board.png)
4-digit 7-segment display and buzzer is mounted on the bottom side of the board.