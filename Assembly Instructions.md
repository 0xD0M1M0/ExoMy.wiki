# Introduction
At this stage you should have all your received all components, all parts printed and cleaned up, your electronics soldered and your software installed and tested.

The mechanical design consists of multiple subassemblies that are assembled first, with the final integration following.

It helps to have the 3D model of the rover open on a laptop in order to see intuitivly how it is assembled.

# Tools
**Necessary Tools**

* Set of allen keys
* Small sized phillips screwdriver
* Medium sized phillips screwdriver
* Set of pliers
* Scissors
* Safety glasses

[[/images/assembly_instructions/00_tools/DSC05662.jpg]]

**Optional Tools**

The following tools are optional but can make the process easier and faster:

[[/images/assembly_instructions/00_tools/DSC05663.jpg]]

# Chassis
Required Parts:
<!-- TODO: Generate Drawing with parts list. -->

Make sure the threaded inserts are installed in the chassis as described [here](../Manufacturing-Instructions#Threads).

## Install Bogie Bearings
Start by installing the bogie bogie bearings with the M4x12 bolts into the chassis. Make sure they are oriented with the hole positioned on the bottom.

[[/images/assembly_instructions/01_chassis/DSC05428.jpg]]

A drill can make the installation process faster. Be careful however not to over tighten the bolt as the thread can easily break.

[[/images/assembly_instructions/01_chassis/DSC05429.jpg]]

Double check the orientation of the bogie bearings on all three. This would be very annoying to change later.

[[/images/assembly_instructions/01_chassis/DSC05430.jpg]]

Look of chassis after installation of bogie bearings.

[[/images/assembly_instructions/01_chassis/DSC05432.jpg]]

## Install Wire Harness and DC/DC Converters
Now install the wire harness containing the switch, connectors and dc/dc convertors.

Start by inserting the power and motor switch into the chassis. Be aware of the notches that prevent the switch from rotating when installed and install the switches according to their cutouts on the chassis.

[[/images/assembly_instructions/01_chassis/DSC05443.jpg]]

Use your spanner or pliers to tighten the motor switch nut.

[[/images/assembly_instructions/01_chassis/DSC05444.jpg]]

View after installation of switches.

[[/images/assembly_instructions/01_chassis/DSC05449.jpg]]

Next up is the installation of the DC/DC converters using the DC/DC hold down bracket and four M3x16 bolts shown bellow. Try not to press on the various components on the board as they can bend and break easily.

[[/images/assembly_instructions/01_chassis/DSC05451.jpg]]

Ensure that the adjustment screw of the DC/DC converter is still accessable and located in the dedicated cutout.

[[/images/assembly_instructions/01_chassis/DSC05454.jpg]]

Route the battery cable allong the right wall of the chassis and tighten the cables down with zip ties. The USB cable is routed through the top of the battery cutout in the dedicated slot.
<!-- TODO: Add a picture of the USB cable cutout -->

[[/images/assembly_instructions/01_chassis/DSC05458.jpg]]

Give the zip tie a kink before inserting it from the bottom in the three designated cutouts. 

[[/images/assembly_instructions/01_chassis/DSC05459.jpg]]

Finally tighten and cut the zip ties.

[[/images/assembly_instructions/01_chassis/DSC05460.jpg]]

[[/images/assembly_instructions/01_chassis/DSC05461.jpg]]

View of chassis after installation of the wire harness.

[[/images/assembly_instructions/01_chassis/DSC05465.jpg]]


## Install Battery Hold Down
With the wire harness secured, it is time to install the battery. Depending on which battery is needed you might have to slightly alter the design of the battery hold down bracket.

[[/images/assembly_instructions/01_chassis/DSC05467.jpg]]

Align the bracket with the chassis and start fastening the bracket with the M3x8 bolts. Here, the thread is cut directly into the plastic. Thus be careful not to overtighten and rip out the thread.

[[/images/assembly_instructions/01_chassis/DSC05468.jpg]]

It is generally good practice to first install all screws loosly and only then tighten them one by one. 

[[/images/assembly_instructions/01_chassis/DSC05469.jpg]]

Now insert the battery from the front with the cables coming out on the bottom.

[[/images/assembly_instructions/01_chassis/DSC05472.jpg]]


## Install Raspberry Pi Hold Down
Next install the brackets that will later hold our Raspberry Pi. The Raspberry Pi itself should not yet be installed however.

[[/images/assembly_instructions/01_chassis/DSC05472.jpg]]

The proceedure is the same as for the battery hold down.

Ensure this time that the bracket is oriented correctly as depicted bellow. The upper screw holes should be closer to the port cutout on chassis.

[[/images/assembly_instructions/01_chassis/DSC05474.jpg]]

[[/images/assembly_instructions/01_chassis/DSC05488.jpg]]

The chassis assembly is done and the assembly continues with the assembly of the three bogies.

# Bogie Assembly
ExoMy comprises of three bogies. Two are mounted on the side and one in the rear. This locomotion design is also used on the ExoMars rover and is called triple bogie.

All three bogies are designed in the same way. In fact, they are one and the same file in SolidWorks with varying dimensions for the side and rear bogie.
Thus, only the assembly of the rear bogie will be showed. The side bogies will be assembled analoguous.


[[/images/assembly_instructions/02_bogie/DSC05508.jpg]]

## Install Steering Motors
Before installing the steering motors, check that you modified as explained in the electronics section [here](../wiki/Manufacturing-Instructions#cable-routing-of-steering-servos). Make sure you install the standard and not the continuous rotation servos into the bogie!

A means of fixating the bogie (vice or a second pair of hands) can help a lot in this assembly phase.

To begin, remove the flange from the servo and store it together with the screw for later.
The servo is placed into the bogie with the axis furthest away from the bogie.
<!-- Picture of how to remove flange from servo.  -->

[[/images/assembly_instructions/02_bogie/DSC05511.jpg]]

Install the three M4x12 button screws on each side as depicted bellow. The final screw hole will be used to mount the cable cover at a later stage.

[[/images/assembly_instructions/02_bogie/DSC05524.jpg]]
<!-- Make annotation in picture to indicate clearer which screw is to be left free  -->

Now, reinstall the flange to the servo motor. It is important to install it at the correct angle, so the wheels can later be steering +-90°.

Place the flange on the shaft and rotate it until the endstop.

[[/images/assembly_instructions/02_bogie/DSC05518.jpg]]

Now the middle position shall be determined.
In our case, the steering motors have a range of motion of 180°. So the flange is rotated away from the endstop by 90° to reach the middle position. If your servo has a different range of motion, you will need to move the servo by range_of_motion/2.

[[/images/assembly_instructions/02_bogie/DSC05519.jpg]]

With the servo in the middle position, remove the flange and place it in a 45° rotate orientation as shown bellow.

[[/images/assembly_instructions/02_bogie/DSC05520.jpg]]

[[/images/assembly_instructions/02_bogie/DSC05521.jpg]]

Mount the flange screw to finish the motor installation.

[[/images/assembly_instructions/02_bogie/DSC05522.jpg]]


## Install Driving Motors on Wheel Brackets
Next, the driving motors shall be installed in the wheel brackets. You can do this directly for all six wheel brackets.

[[/images/assembly_instructions/02_bogie/DSC05527.jpg]]

Again, make sure you have the continuous rotation servo.

Begin with routing the cable through the wheel bracket.

[[/images/assembly_instructions/02_bogie/DSC05530.jpg]]

The cable should be sitting neatly in the cable channel behind the motor. Make sure it does not stick out of the wheel bracket at the bottom.

[[/images/assembly_instructions/02_bogie/DSC05531.jpg]]

With the cable snuggly routed, it is time to fasten the motor to the bracket. Use again the M4x12 button head screws.

[[/images/assembly_instructions/02_bogie/DSC05532.jpg]]

Do not install the wheels yet. First, the driving motors have to be calibrated, which will be done in the final integration.

[[/images/assembly_instructions/02_bogie/DSC05534.jpg]]

## Install Wheel Assembly
[[/images/assembly_instructions/02_bogie/DSC05535.jpg]]

Make sure the servos are positioned in the middle position as described above. Pay attention that you use the correct wheel bracket. Two versions exist that have the cable channels routed either on the left or right side. The rear and side bogie have the versions swapped so make sure to check for each which version to use where. Otherwise you will have too much slack in your cable.
<!-- TODO: Add graphic of where the left and right wheel bracket shall be used. -->

Now place the wheel bracket under the servo flange.

[[/images/assembly_instructions/02_bogie/DSC05536.jpg]]

Move the cable all the way to the back, so it is flush against the wheel bracket.

[[/images/assembly_instructions/02_bogie/DSC05537.jpg]]

Slide the wheel bracket mounting plate in. This bracket will also clamp and fixate the cable of the driving motor.

[[/images/assembly_instructions/02_bogie/DSC05536.jpg]]

[[/images/assembly_instructions/02_bogie/DSC05537.jpg]]

Rotate the servo so you have access to the two mounting holes.
Use the M3x8 socket head screws to fixate the wheelbracket to the steering motor.

[[/images/assembly_instructions/02_bogie/DSC05540.jpg]]

[[/images/assembly_instructions/02_bogie/DSC05541.jpg]]

## Route Cables and Fix with Zip Ties
To finish the bogie assembly, the cables have to be routed nicely along the bogie.
Four zip ties and two PWM extension cables are needed for this step.

[[/images/assembly_instructions/02_bogie/DSC05545.jpg]]

Begin by routing the driving motor cable up to the cable channel.
[[/images/assembly_instructions/02_bogie/DSC05542.jpg]]


Next, connect the PWM extension cable to the driving motor cable. The connector can only be plugged easily in one way, so make sure you don't force it in the wrong way around.

Move the steering motor to both end stops and ensure that enough play is available for the steering motor to turn it's full range of motion.
[[/images/assembly_instructions/02_bogie/DSC05554.jpg]]

[[/images/assembly_instructions/02_bogie/DSC05555.jpg]]


Then lay both the steering and driving cables into the cable channel. The extension connector was positioned between the two zip tie cut outs in our case. This might be different for you, if you have different motors with different cable lengths.
[[/images/assembly_instructions/02_bogie/DSC05547.jpg]]

Install the two zip ties but do not fully tighten them yet!
[[/images/assembly_instructions/02_bogie/DSC05548.jpg]]

Place the bogie cable cover on top of the bogie to check the fit of the cables. The cover should sit flush on the bogie without clamping down on any cables.

Once the cable cover is fitting neatly, double check the range of motion of the steering motors and adjust the cables accordingly.

Then tighten and cut the zip ties.
[[/images/assembly_instructions/02_bogie/DSC05556.jpg]]

[[/images/assembly_instructions/02_bogie/DSC05557.jpg]]

The cable cover will only be installed at final integration so put aside and carry on with the assembly of the other two bogies.
[[/images/assembly_instructions/02_bogie/DSC05558.jpg]]

# Head
ExoMy's head consists of eyes, a mouth and a Raspberry Pi camera.

[[/images/assembly_instructions/03_head/DSC05558.jpg]]

## Install Eyes
Begin by inserting the pupil into the eye white. Gently push it into the eye white. Pay attention that you insert the pupil from the correct side as depicted bellow.

[[/images/assembly_instructions/03_head/DSC005561.jpg]]

[[/images/assembly_instructions/03_head/DSC005562.jpg]]

With both eyes assembled you can install them into the head. Take the M3x6 countersink screws and mount the eyes to the head. The threads are once again cut. Pay attention not to overtighten the screws as the screw hole is not very deep.

[[/images/assembly_instructions/03_head/DSC005567.jpg]]

[[/images/assembly_instructions/03_head/DSC005568.jpg]]

[[/images/assembly_instructions/03_head/DSC005570.jpg]]

## Install Mouth

The mouth is held in place by a 3D printed spring that pushes down on it. To remove and install the mouth, the spring shall be pushed up.

[[/images/assembly_instructions/03_head/DSC005571.jpg]]

Install the spring using the same M3x6 countersink screws as used for the eyes.

[[/images/assembly_instructions/03_head/DSC005572.jpg]]

To install the mouth push up the latch from the back of the head.

[[/images/assembly_instructions/03_head/DSC005573.jpg]]
<!-- TODO: Better picture of how to install mouth -->

[[/images/assembly_instructions/03_head/DSC005574.jpg]]

## Mount Camera
Next, the camera will be installed.

[[/images/assembly_instructions/03_head/DSC005588.jpg]]

Use the M2x5 screws to mount the camera. Pay attention that it faces the right way. Do not connect the cable. This will be done at a later stage.

[[/images/assembly_instructions/03_head/DSC005589.jpg]]

Then screw in the two M3x8 screws so they stay in place. Leave the camera out for now.
[[/images/assembly_instructions/03_head/DSC005590.jpg]]

With the screws in place, you can now hook the camera over the top and tighten the screws.
[[/images/assembly_instructions/03_head/DSC005591.jpg]]

[[/images/assembly_instructions/03_head/DSC005592.jpg]]

# Top Assembly

The top assembly comprises of the solar panels, the top, the head and the mast.

[[/images/assembly_instructions/04_top/DSC005577.jpg]]

## Install Solar Panels
Begin by installing the solar panels onto the top. They solar panels are screwed in from the bottom using M3x8 socket head screws.

[[/images/assembly_instructions/04_top/DSC005578.jpg]]

[[/images/assembly_instructions/04_top/DSC005579.jpg]]

[[/images/assembly_instructions/04_top/DSC005580.jpg]]

[[/images/assembly_instructions/04_top/DSC005581.jpg]]

## Install Mast and Head
Nextn mount the mast to the head using the same M3x8 socket head screws.

[[/images/assembly_instructions/04_top/DSC005582.jpg]]

Then mount the mast and head to the top.

[[/images/assembly_instructions/04_top/DSC005584.jpg]]

The final top assembly should be sneakly smiling at you as shown bellow.

[[/images/assembly_instructions/04_top/DSC005594.jpg]]



# Final Integration

This is the final stage of the build and soon you will be able to drive ExoMy!

In the final integration, the bogies will be mated with the chassis, the electronic connected, the motors calibrated and finally the wheels installed.

[[/images/assembly_instructions/05_integration/DSC005596.jpg]]

A cardboard box (or the dedicated ExoMy maintenance stand (coming soon)) help with the installation of the bogies. The box should be a bit thinner then the body and high enough so the wheel brackets + wheels do not touch the table.

## Mount Bogies to Chassis
The installation of the bogie is quite a bit easier if the chassis if done by two people together. It's also more fun! :)

The first step is to give ExoMy a pair of legs by installing the three bogies.

[[/images/assembly_instructions/05_integration/DSC005599.jpg]]

Connect the PWM extension cables to the rear steering motor and the side drive motors. The cables of the side steering motors should be long enough to reach the PWM control board.

[[/images/assembly_instructions/05_integration/DSC005601.jpg]]

Install the M4x25 button head screw around which the bogie pivots into the bogie. Only screw it until it slightly comes out on the other side.

[[/images/assembly_instructions/05_integration/DSC005696.jpg]]

[[/images/assembly_instructions/05_integration/DSC005603.jpg]]

Feed the cables through the bogie bearing channel. Feeding the extension connectors through the bearing might take a bit of patience.

[[/images/assembly_instructions/05_integration/DSC005604.jpg]]

Screw the pivot bolt into the bogie bearing. In order to set the play of the bogie bearing, tighten the bolt until you feel a lot of resistance in pivoting the bogie. Then loosen it until the bogie can be rotated easily again.

[[/images/assembly_instructions/05_integration/DSC005606.jpg]]

Make sure there are no visible air gaps between the bogie and the chassis or the bogie and the screw head. 

[[/images/assembly_instructions/05_integration/DSC005607.jpg]]

The rear bogie assembled should look something like this.
[[/images/assembly_instructions/05_integration/DSC005609.jpg]]

With the cables routed into the body, it is time to hide them under the cable covers.

Begin with the rear cover and place it on top of the bogie. Nake sure no cables are clamped inbetween the cover and the bogie.

Then screw the M4x16 button head into the bogie to tighten it down. Be careful not to overtighten these as the cable cover is purposfully not fully supported underneath. This makes the the cable cover bend down towards the center, which leads to a snugger fit.
<!-- todo Double check which screw to use for this! Length and head-->

[[/images/assembly_instructions/05_integration/DSC005612.jpg]]

After install the screws on the outside of the bogie, insert the center screw, again making sure not to clamp down on any cables.

[[/images/assembly_instructions/05_integration/DSC005613.jpg]]

Proceed to the side bogie cable covers. Be careful when you mount them behind the center steering motors. Wiggle it around the cable but never force it.

The installation proceedure is otherwise identical to the rear bogie cable covers.

[[/images/assembly_instructions/05_integration/DSC005614.jpg]]

[[/images/assembly_instructions/05_integration/DSC005615.jpg]]

Now insert the cables from all bogies into the cable guidance inside of the chassis.

<!-- TODO: add pictures of bearing bracket. -->

Use velcro or zip ties to bundle the four cables coming from each bogie together to finish of the bogie installation!

[[/images/assembly_instructions/05_integration/DSC005616.jpg]]


## Install Raspberry Pi
- only three standoffs because of wifi

## Connect Wire Harness
## Install Cable Covers
## Connect Cables
- triple check that PWM are connected correctly


## Install Top
- Plug camera only in with power off.
- Install Camera after top is mounted

## Insert Hat

## Insert Battery
- Make sure battery switch is off.

## Turn ExoMy on! :)
- Checklist before turning it on

## Determine Mapping

## Calibrate Driving Motors

## Calibrate Steering Motors


## Install Wheels