In this chapter you will be learning how to solder and adjust the wire harness, solder the PWM board, reroute the cable of the steering servos and finally test the electronics.

The instructions were made at home during the COVID-19 quarantine, thus some tools and parts look slightly different, than in the other parts of the instructions.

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

It is always a good idea to rigidly mount the helping hand to the table.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9143.jpg]]


## Soldering of Wire Harness
The wire harness can be soldered using different kinds of wires. In this instruction, solid core wire was used. The wire harness in other parts of the instructions contains stranded wire however.

### Required Parts
Begin by making sure you have the required parts as depicted bellow.

[![Electronics_BoM](/esa-prl/ExoMy/wiki/v1.0.2/Technical_Drawings/JPEG/MI_Wire_Harness_BoM.jpg)](/esa-prl/ExoMy/wiki/v1.0.2/Technical_Drawings/PDF/MI_Wire_Harness_BoM.pdf)

[Download PDF](/esa-prl/ExoMy/wiki/v1.0.2/Technical_Drawings/PDF/MI_Wire_Harness_BoM.pdf)

[Download Parts List](/esa-prl/ExoMy/wiki/v1.0.2/Technical_Drawings/CSV/MI_Wire_Harness_BoM.csv)

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9144.jpg]]

[[/images/manufacturing_instructions/electronics/ExoMy_bb.jpg]]

Throughout the tutorial it is always recommended to double check your progress with the schematic depicted above.

### Solder Switch 1
First, all cables connected to switch 1 are measured and cut within the body. Be generous and measure them longer then necessary.

If you are using solid core wires, it is recommended to twist them for a tidier look and to reduce electromagnetic interferences. Cut your cables a good portion longer in that case as the twisting will shorten the total cable lenght.

The cables to be cut are:

- Switch 1 -> Battery - GND & V+
- Switch 1 -> DC/DC 2 (Raspberry Pi) - GND & V+
- Switch 1 -> Switch 2 (motor switch) - V+
- Switch 1 -> DC/DC 1 (motors) - GND

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9145.jpg]]

Remove the insulation from all cables.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9154.jpg]]

Twist the GND cables going from switch 1 to DC/DC 1 & 2 and the V+ cables going from switch 1 to DC/DC 1 and switch 2.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9148.jpg]]

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9149.jpg]]

Then solder them to the middle pin of switch 1. Solder the battery cable to the outer pin of the switch.


[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9147.jpg]]

Use a multimeter (in beeper mode) to double check that the GND wires and the V+ wires are connected correctly. 

The switch should look like this after all cables are soldered correctly.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9153.jpg]]


Cut the heat shrink tubing to size and place it over the switch contacts.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9155.jpg]]

Use a heat gun or a lighter to shrink the tubing.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9156.jpg]]

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9157.jpg]]

### Solder cables to DC/DC 1

Measure and cut the cables from DC/DC 1 to the PWM board. Again, cut the cables a tad to long. They can always be shortened later.

The black cable is connected to 'OUT-' and the red cable to 'OUT+'. 

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9161.jpg]]


### Solder USB cable to DC/DC 2
Begin again by laying out the cable and cutting it to length.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9204.jpg]]

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9205.jpg]]

If you are using a USB data cable you will have to find the GND and V+ strands. If you are using a USB power cable, it should only contain a black 'GND' and a red 'V+' wire.

In our case, there were two unshielded bundles of wires as GND and a red wire with V+.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9206.jpg]]

Twist the GND wires together and cut away the data cables (orange, green).

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9207.jpg]]

Before soldering the cable to DC/DC 2 make sure you place a piece of heat shrinking tube over the cable.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9208.jpg]]

Solder the GND cables to 'OUT-' and the red cable to 'OUT'.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9209.jpg]]

Shrink the previously place heat shrinking tube as depicted bellow.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9210.jpg]]



### Solder Switch 2
In case your switch has three connectors (ON-ON type switch), remove one of the side connectors to change it into a ON-OFF type switch. This will reduce the chance of shorts.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9195.jpg]]

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9196.jpg]]

Next, measure a cable from switch 2 to DC/DC 1 and solder it to the middle terminal.  

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9197.jpg]]

Place a piece of heat shrink tube over the shortest red cable coming from switch 1.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9198.jpg]]

And solder said cable to switch 1.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9199.jpg]]

Place a second piece of heat shrink tube and shrink it.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9200.jpg]]

Make a test fit in the body. It should look similar to the picture bellow.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9212.jpg]]

### Solder Battery Connector
Depending on the battery used, a different battery connector has to be used.

Before soldering, place two pieces of heat shrinking tube over the cable and then solder them to the connector.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9215.jpg]]

Shrink the heat sink tubing in the same fashion as before. 


### Solder DC/DC 1 and 2 with switch 1 and 2

You should now have both DC/DCs with cables soldered on their OUT pads and a wire

Make sure you connect the DC/DC 2 (with USB cable) directly to switch 1. DC/DC 2 (wires without connector) has to be soldered to the output of switch 2 and GND coming from switch 1.

Place them in a helping hand solder the parts as shown bellow.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9216.jpg]]

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9217.jpg]]

If your harness looks as follows proceed to set the DC/DC converter voltage as described in the next chapter.

[[/images/manufacturing_instructions/electronics/01_wire_harness/IMG_9218.jpg]]

## Setting DC/DC Converters Voltages

The output voltage of the DC/DC converters can be adjusted using the blue potentiometer. It is important to carefully set the correct voltage in order not to damage the Raspberry Pi or the motors. You will need the wire harness, that you finished in the previous step, the LIPO, a thin flathead screwdriver and a multimeter (preferably with some clamps).

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05434.jpg]]

Turn off the power and motor switch and connect the LIPO to the wire harness.

The DC/DC converter with the USB cable will power the Raspberry Pi and should be set to 5V.

Activate the main switch and measure the voltage between the two output terminals on the Raspi DC/DC converter. It helps to use a friend or some multimeter clamps to hold a steady connection to the terminals while you adjust the potentiometer.

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05439.jpg]]

Check in the motor datasheet, what the maximum rated voltage of the motors is. Our motors are rated for 6.0V, so the motor's DC/DC is set to 6.0V in the same way as the Raspi DC/DC converter.

[[/images/manufacturing_instructions/electronics/02_dc_dc_calibration/DSC05441.jpg]]

## Soldering of PWM Board
Sometimes the PWM boards are shipped with the connectors not soldered yet. If that is the case for you, you need to solder the connectors in place. [Here](https://vimeo.com/234953806) you can find a good instructional video on how it is done. The video uses long headers, but our guide uses short ones.

## Testing of Electronics
For this test you will need:

- Raspberry Pi with the software installed as described [here](Software-Instructions)
- Charged LiPo
- PWM board
- Servo
- HDMI cable
- Display
- Mouse and keyboard

The test should verify that the electronics, PWM board and servo motors work as expected. You will move a single motor using a command line script. It is recommended that you do this with a continuous and a standard servo motor.

1. **Connect all electronics as shown in the schematics [above](Electronics#Required-Parts).**
1. **Disconnect the Lipo and set all switches to OFF**
2. **Connect the Lipo**
   1. Nothing should happen
3. **Set the switch 1 to ON**
   1. The Raspberry Pi should boot, which is visible by the blinking LED.
4. **Measure on the input pins of the PWM board**
   1. Voltage should be 0V
5. **Set switch 2 to ON**
   1. Measurement on the input pins should show your set voltage now (6.0V in our case).
5. **Connect motors**
   1. Turn Switch 1 OFF.
    2. Plug a continous and a standard servo motor into the PWM board. Make note of the pin number as you will need it in the next step.
    3. Turn Switch 1 ON.
6. **Test the motors**
   1. On the Raspberry Pi start the motor_config_docker as described [here](Software-Instructions#Run-Docker-Containers)
   2. Make sure you are in folder `/root/exomy_ws/src/exomy/scripts` and otherwise run `cd /root/exomy_ws/src/exomy/scripts`
   3. Run the motor test script with `python motor_test.py PIN_NUMBER` where you replace `PIN_NUMBER` with the one where you connected your motor to.
   4. Choose `2. Incremental positioning`.
   4. You can now play around with the motor and verify that it works as intended.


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