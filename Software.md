I used Visual Studio Code with the Arduino extension to program the sketch for the app, but you can also use the Arduino programming editor. Installing a board definition for the ATTiny85 is required, and you can download [ATTinyCore board definition](https://github.com/SpenceKonde/ATTinyCore) using the Arduino board manger by adding that url to the list of board manger urls in Preferences.
 

The software for this device is structured as follows:

| Class | Responsibility |
| --- | --- |
| Mini.ino | Setup, loop and sleep cycle |
| Common | Shared constants including the required value for oscillator calibration and tuned frequencies for the buzzer. See below. |
| Timer | Manage the state of the application by knowing the timer the timer should elapse. |
| Audio | Play tones on the buzzer at given times |
| Display | Sends time remaining to the display |
| Input | Reads button presses and interprets commands that increase the timer value |
| Power | Sends the device to sleep after the alarm has buzzed for 30 seconds |


## Oscillator calibration

The built in oscillator in ATTiny85 needs to be calibrated to improve timing accuracy. This can be done by setting the OSCAL register and I've named that value as the constant DEVICE_OSCILLATOR_CALIBRATION in Common.h. You must set this value to match your ATTiny85, and I used this sketch from [Tuning ATtiny internal oscillator](http://becomingmaker.com/tuning-attiny-oscillator/):
``` arduino
// Timer/Counter0 Compare Match A interrupt handler 
ISR (TIMER0_COMPA_vect) {
   PORTB ^= 1 << PINB4;        // Invert pin PB4
}
 
void setup() {
    OSCCAL = NN;                // User calibration
    pinMode(4,OUTPUT);          // Set PB4 to output
    TCNT0 = 0;                  // Count up from 0
    TCCR0A = 2 << WGM00;        // CTC mode
    if (CLKPR == 3)             // If clock set to 1MHz
        TCCR0B = (1<<CS00);     // Set prescaler to /1 (1uS at 1Mhz)
    else                        // Otherwise clock set to 8MHz
        TCCR0B = (2<<CS00);     // Set prescaler to /8 (1uS at 8Mhz)
    GTCCR |= 1 << PSR0;         // Reset prescaler
    OCR0A = 49;                 // 49 + 1 = 50 microseconds (10KHz)
    TIFR = 1 << OCF0A;          // Clear output compare interrupt flag
    TIMSK |= 1 << OCIE0A;       // Enable output compare interrupt
}
 
void loop() {}
```

This sketch outputs a 10kHz square wave on pin PB4 is the same as the button input pin in my project. I probed this pin using the frequency counter in my oscilloscope, and the "binary search" principle to find the optimal value for OSCCAL. All of this was done while the kitchen timer was hooked up to the computer and uploading sketches with new values is pretty fast, but it is possible to improve this by using the buttons to increase and decrease the value.

## Audio frequency tuning

The cheap passive buzzers I bought works best at specific frequency (that is, they sound terrible expect some frequencies where they are able to carry a tone). To identify these frequencies, I made a modification of the sketch to beep once every second, increase and decrease frequency by using the +1 and +10 input buttons and output the frequency on the display. This source is available in the [spike/audio branch](https://github.com/joaroyen/arcade-kitchen-timer/tree/spike/audio).

Update the AUDIO_FREQUENCY_* constants in Common.h with the values that works best for your buzzer.

## Visual Studio Code

The Arduino extension added a entry for the `c_cpp_properties.json` file to the `.gitignore` file because the paths is by default based on your user folder. I made some changes to this and added paths to more directories for include files, and I believe you can do something similar to improve intellisense in VS Code. 

``` json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${env:LOCALAPPDATA}\\Arduino15\\packages\\ATTinyCore\\hardware\\avr\\1.1.4\\cores\\tiny",
                "${env:LOCALAPPDATA}\\Arduino15\\packages\\ATTinyCore\\hardware\\avr\\1.1.4\\variants\\tinyX5",
                "${env:ProgramFiles(x86)}\\Arduino\\hardware\\tools\\avr\\avr\\include",
                "${env:ProgramFiles(x86)}\\Arduino\\hardware\\tools\\avr\\lib\\gcc\\avr\\4.9.2\\include",
                "${workspaceRoot}"
            ],
            "browse": {
                "limitSymbolsToIncludedHeaders": false,
                "path": [
                    "${env:LOCALAPPDATA}\\Arduino15\\packages\\ATTinyCore\\hardware\\avr\\1.1.4\\cores\\tiny",
                    "${env:LOCALAPPDATA}\\Arduino15\\packages\\ATTinyCore\\hardware\\avr\\1.1.4\\variants\\tinyX5",
                    "${env:ProgramFiles(x86)}\\Arduino\\hardware\\tools\\avr\\avr\\include",
                    "${env:ProgramFiles(x86)}\\Arduino\\hardware\\tools\\avr\\lib\\gcc\\avr\\4.9.2\\include",
                    "${workspaceRoot}"
                ]
            },
            "intelliSenseMode": "msvc-x64"
        }
    ],
    "version": 3
}
```
