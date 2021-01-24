The new version of ROS is being developed, called ROS2 and first stable versions are released. 
Since ROS2 was still in it's early phase when ExoMy was developed, it was chosen to first write the code in the older version of ROS.
Since ROS2 got more and more stable, it was time to convert the ExoMy code.
This page should explain how to setup ExoMy for ROS2.

# Setup
ROS2 only runs on 64-bit systems. 
Raspberry Pi OS is about to be published as a 64-bit version, but currently only a beta version is available.
Download the file from https://downloads.raspberrypi.org/raspios_arm64/images/ and use the [Raspberry Imager Tool](https://www.raspberrypi.org/documentation/installation/installing-images/) to write it to your SD card.

All other steps are similar to the [Software Instructions](Software-Instructions), in the repository the `ros2/foxy` branch needs to be checked out.

For the config scripts you need to use `python3` to launch, since this is the new standard in ROS2.


# Open Issues
- The web control is not working yet