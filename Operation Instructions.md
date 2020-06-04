# Control
ExoMy can be controlled using a USB gamepad or a web interface. Both website and gamepad control should work out of the box assuming that the autostart docker was installed as described in the [software-instructions](software-instructions)

## Website Control

[[/images/operation_instructions/tabletui.png]]

The web interface is cheap, intuitive and offers great telecommanding possibilities with the built in camera view. 


To use the the web interface the Raspberry Pi and the control device need to be connected to the same network. Either you connect both to your home wifi or you let the Raspberry host it's own wifi as described [here](software-instructions#setup-wifi-hosting) and connect the control device to it.

For both ways you need to find out the ip-address of the Raspberry Pi. Open a terminal on the Pi and type `ifconfig`.  The entry `wlan0` should show you the ip.

Open a browser on your control device and type the ip-address in the address bar. Add `:8000` at the end and press enter. The WebUI should load. 

## Gamepad Control
The usage of a gamepad is recommended in scenarios where the wifi is congested (conferences with dozens of smartphones) or highest reliability or the lowest possible latency is asked.

The mapping is programmed as follows:
[[/images/operation_instructions/ExoMy_GamePad_Mapping.png]]

# Battery Recharging

Special attention should be paid when working with Lithium Polymer (LiPo) batteries.
Rogers Hobby Center maintains a great [in-depth guide](https://rogershobbycenter.com/lipoguide) on how to work with and charge LiPo batteries.
It is recommended to read the whole guide.

# Changing Hats

There is a variety of hats to decorate ExoMy with.

[[/images/operation_instructions/DSC05667.jpg]]

The dedicated hat rack provides a convenient storage for your favourite hats.

To change a hat simply take it out of the back of ExoMy's head and insert the new one.

Head over to the [[3D printing instructions|3D-Printing#optional-creating-custom-hat-or-mouth]] to learn how you can to design your own hat.

# Changing Mouth

**Removing Mouth**

1. Remove the hat
2. Push the spring up
3. From the back of the head, push the mouth out.

**Inserting Mouth**
1. Push spring up
2. Insert mouth
