Most of the wiring that needs to be handled is for power distribution. For each panel, a small channel should be drilled that will allow for about 3 cables' worth of space.

The power cable can be any old cable (4 conductor, 22 AWG cable was used for the three prototype panels). Solder two wires in the cable to the +5V and GND pads on the side of the LED strip that also has a DOUT pad at the end. The other ends of the same wires will connect to the power supply.

The next step is supplying power to the LED drivers. Cut a microUSB cable and solder the red wire to +5V and the black wire to GND on the other end of the power strip. This will allow us to power the Raspberry Pi Zero W from LED power.

Take the Teensy-LC and solder a wire of appropriate length to pin 17. Solder the other end to the LED strip to the pad marked DIN (this pad will be present on the side of the LED strip where the RPi0 is wired to). This will allow the Teensy to control the LEDs.

Finally, connect the Teensy-LC to the Raspberry Pi Zero W using a USB OTG adapter and a short microUSB cable.