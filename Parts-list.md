Here is the complete list of all of the parts I've used to build one Arcade Kitchen Timer Mini. Keep in mind that the links provided are for the source I used, but they may not be available anymore and you may be able to find cheaper sources.

## Electronics

* 1 - [ATTINY85-20P](https://www.ebay.com/itm/381838383559)
* 1 - [MAX756CPA](https://www.ebay.com/itm/272619261014)
* 1 - [MAX7219CNG](https://www.ebay.com/itm/201415055794)
* 2 - [Resistor 1K](https://www.ebay.com/itm/192074917475)
* 1 - [Resistor 10K](https://www.ebay.com/itm/192074917475)
* 2 - [Resistor 33K](https://www.ebay.com/itm/192074917475)
* 1 - [Resistor 68K](https://www.ebay.com/itm/192074917475)
* 1 - [Resistor 100K](https://www.ebay.com/itm/192074917475)
* 1 - [Resistor 1M](https://www.ebay.com/itm/192074917475)
* 1 - [Potentiometer 1K](https://www.ebay.com/itm/221921824389)
* 2 - [Ceramic Capacitor 0.1uF](https://www.ebay.com/itm/252358753188)
* 1 - [Ceramic Capacitor 10uF](https://www.ebay.com/itm/252358753188)
* 1 - [Aluminium Electrolytic Capacitor 100uF](https://www.elfadistrelec.no/en/aluminium-electrolytic-capacitor-100-uf-25-vdc-panasonic-automotive-industrial-systems-eeufr1e101/p/30014014)
* 1 - [Aluminium Electrolytic Capacitor 220uF](https://www.elfadistrelec.no/en/aluminium-electrolytic-capacitor-220-uf-25-vdc-panasonic-automotive-industrial-systems-eeufc1e221/p/30013760)
* 1 - [Inductor 22uH](https://www.elfadistrelec.no/en/inductor-radial-22-uh-10-panasonic-automotive-industrial-systems-elc09d220f/p/15800313)
* 2 - [NPN Transistor 2N3904](https://www.ebay.com/itm/171732366815)
* 2 - [Schottky Diode 1N5817-B](https://www.ebay.com/itm/401113455431)
* 1 - [7-segment 4-digit display time score, 0.56 inch, common cathode](https://www.ebay.com/itm/161815343736)
* 1 - [Universal passive buzzer 12MM](https://www.ebay.com/itm/172625049194)
* 1 - [2.54mm 1x2 pin header terminal and housing connector](https://www.ebay.com/itm/381675244871)
* 1 - [2.54mm 1x6 pin header terminal and housing connector](https://www.ebay.com/itm/401255861948)
* 1 - [2.54mm 2x3 6 pin straight shrouded header IDC Socket](https://www.ebay.com/itm/381533951248)
* 1 - [2.54mm 1x2 single row straight male pin header](https://www.ebay.com/itm/180974247480)
* 1 - [Jumper short circuit cap](https://www.ebay.com/itm/252517832582)

## Software

* AVR Programmer

  I used [USBtinyISP AVR Programmer](https://www.adafruit.com/product/46) to upload sketches to the ATTiny85. [USBASP 2.0](https://www.ebay.com/itm/311565595115) programmers are cheaper alternatives as long you have the 10 to 6 pin adapter.

* Frequency counter

  This is required to calibrate the ATTiny oscillator. I used the built in hardware counter in [Rigol DS1054Z](https://www.rigolna.com/products/digital-oscilloscopes/1000z/), but [EEVBlog BM235 Multimeter](http://www.eevblog.com/product/bm235-multimeter/) should be capable of frequency counting.

## Enclosure
* ~110 grams of filament for your 3D printer
* [Hook-up Wire Spool Set - 22AWG Stranded-Core - 6 x 25ft](https://www.adafruit.com/product/3111)
* [2x AA battery clips](https://www.ebay.com/itm/400899520657)

  I couldn't find any dedicated battery clips, so I bought these and ripped the clips our of those enclosures.

* [3x 12mm waterproof momentary push buttons](https://www.ebay.com/itm/201538126654)
* [2x 50mm M3 Allen Hex Socket Cap Screw](https://www.ebay.com/itm/182022519670?var=482637707603)
* [2x M3 Threaded Blind Rivet Nut Insert](https://www.ebay.com/itm/172433274004)
* [2.5mm Allen key](https://www.ebay.com/itm/222548831665)
* [4x 12.7x12.7 Self Adhesive Rubber Feet](https://www.ebay.com/itm/131988235938)
* [Heat shrink sleeving tubing](https://www.ebay.com/itm/401462773594)
* [Red Transparent PVC/Acetate Plastic Film](https://www.ebay.com/itm/172620608084)

  This improve the contrast of the red 7-segment led display.

* Super glue to fasten the nut inserts into the top body
