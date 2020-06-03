[[/images/manufacturing_instructions/electronics/ExoMy_bb.jpg]]
## Tools

**Necessary Tools**
* Soldering iron and lead
* Pliers
* Multimeter 

**Optional Tools**
* Helping hands
* Insulation stripping tool

[[/images/manufacturing_instructions/electronics/00_tools/DSC05666.jpg]]

[[/images/manufacturing_instructions/electronics/00_tools/DSC05434_Multimeter_Only.jpg]]

## Soldering of Wire Harness
Solder the wire harness as shown in the schematic at the top of the site.

0. Parts Required
1. Measure cables in body
2. Solder cables to Switch 1
3. Solder Cables to DC/DC
4. Solder Cables to Switch 2
5. Solder USB Cable to DC/DC

## Soldering of PWM Servo Hat

https://vimeo.com/234953806

## Setting DC/DC Converters Voltages

The output voltage of the DC/DC converters can be adjusted using the blue potentiometer. It is important to carefully set the correct voltage in order not to damage the Raspberry Pi or the motors. You will need the wire harness, that you finished in the previous step, the LIPO, a thin flathead screwdriver and a multimeter (preferably with some clamps).

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05434.jpg]]

Turn off the power and motor switch and connect the LIPO to the wire harness.

The DC/DC converter with the USB cable will power the Raspberry Pi and should be set to 5V.

Activate the main switch and measure the voltage between the two output terminals on the Raspi DC/DC converter. It helps to use a friend or some multimeter clamps to hold a steady connection to the terminals while you adjust the potentiometer.

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05439.jpg]]

Check in the motor datasheet, what the maximum rated voltage of the motors is. Our motors are rated for 6.0V, so the motor's DC/DC is set to 6.0V in the same way as the Raspi DC/DC converter.

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05441.jpg]]
## Soldering of PWM board
<!-- TODO by education -->
Sometimes the PWM boards are shipped with the connectors not soldered yet. If that is the case for you, you need to solder the connectors in place.

## (Optional) Cable Routing of Steering Servos
For a cleaner aesthetic and 100 style points, it is recommended to route the cable of the steering motors inside of the casing instead of externally.

<!-- TODO Add before and after Picture -->
*This step isn't required, but neither is bathing. Think about it.*

Begin by fixing the motor in a vise and removing the screws.

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05493.jpg]]

Remove the cap to reveal the PCB.

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05496.jpg]]

Next, **carefully** cut a slit into the black plastic seal using pliers. It will be move to the other side of the casing after rerouting the cable.

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05497.jpg]]

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05498.jpg]]

The cable will afterwards run across the PCB. The Pins from the components would spike it and create a short.

It is thus very important to cut the pins as short as possible. Use your pliers to carefully cut the pin in the center, where the cable will be laying.

Do not cut multiple pins at the time as you could rip out traces from the circuit board by doing so.

**The cut off pins will fly away! Wear safety glasses!**

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05500.jpg]]

Route the cable across the freshly cut path and reattach the previously cut cable seal.

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05503.jpg]]

Now, reinstall the cap. Make sure reorient it so the cutout in the cap is on the side of the seal! Otherwise, your cable will not fit.

[[/images/manufacturing_instructions/electronics/04_servo_modification/DSC05504.jpg]]

## Testing of Electronics

1. **Disconnect the Lipo and set all switches to OFF**
2. **Connect the Lipo**
   1. Nothing should happen
3. **Set the switch 1 to ON**
   1. The Raspberry Pi should boot, which is visible by the blinking LED
4. **Measure on the input pins of the PWM board**
   1. Voltage should be 0V
5. **Set Switch 2 to ON**
   1. Measurement on the input pins should show your set voltage now (6.0V in our case)