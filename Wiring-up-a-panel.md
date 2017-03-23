Most of the wiring that needs to be handled is for power distribution. For each panel, a small channel should be drilled that will allow for about 3 cables' worth of space.

For power, I used 16 AWG speaker wire (tested with an 18 foot length, worked fine). Solder the wire with white stripe to GND and the wire without a stripe to 5V (it might be easiest to cut the connector on the panel and splice the wires coming from the connector together with the speaker wire). The other end of the speaker wire will connect to the power supply. **BE VERY CAREFUL WITH THE WIRE GAUGE AND LENGTH** since too low of a voltage will cause the Pi Zero W to fail to boot!

The next step is supplying power to the LED drivers. Cut a microUSB cable and solder the red wire to +5V and the black wire to GND (using one of the pads on the LED strip, perhaps). This will allow us to power the Raspberry Pi Zero W from LED power.

Take the Teensy-LC and solder a wire of appropriate length to pin 17. Solder the other end to the LED strip to the pad marked DIN at one of the ends of the LED strip (pay attention to make sure you're soldering to the right end!). This will allow the Teensy to control the LEDs.

Finally, connect the Teensy-LC to the Raspberry Pi Zero W using a USB OTG adapter and a short microUSB cable.