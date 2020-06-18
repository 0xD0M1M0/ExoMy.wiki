# Overview
[[images/software_instructions/architecture_overview.svg]]

All the software of ExoMy runs on a Raspberry Pi with the standard Raspberry Pi OS operating system and should be independent of the used versions. To realize that a software called Docker is used, that runs an Ubuntu operating system with the ROS framework. The code in the end is mainly written in Python.

## Raspberry Pi and Raspberry Pi OS
The original ExoMy uses a Raspberry Pi 4 Model B with the image "Raspberry Pi OS Buster with desktop". At the time of creation this was the newest Raspberry Pi model and had some advantageous properties like:
- On-board Wi-fi and Bluetooth
- USB-C power supply
- Powerful processor

Since Raspberry Pi OS (formerly called Raspbian) is the official OS of the Raspberry Pi it supports the most features of the hardware. The desktop version helps users that are not familiar with command lines yet.

More information about the Raspberry Pi can be found [here](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) and about Raspberry Pi OS [here](https://www.raspberrypi.org/documentation/raspbian/).
## Docker
Docker is a software that virtualizes an operating system in a defined configuration and therefore ensures always the same system setup for the ExoMy code to run.

Since Docker is a widely used software tool, plenty of [tutorials](https://www.docker.com/get-started) and [descriptions](https://www.docker.com/resources/what-container) can be found online.

The three most important terms regarding Docker are:
### Dockerfile
A Dockerfile is plain text file, that can be seen as a recipe or blueprint for a Docker image. In the Dockerfile you define each step that should be executed to create your image, for example installing software.

The Dockerfile takes a base operating system (Raspberry Pi OS in our case) and configure it to best fit the use case, for example installing software.

### Docker Image
A Docker image is a template that contains everything to create a Docker container. Docker images are mostly based on another image (Ubuntu in our case), that represents an operating system. With additional customizations to the base image you can tailor them to fit your application best.

### Docker Container
A container is a runnable instance of an image. When started it runs your application.

## ROS
*"The Robot Operating System (ROS) is a set of software libraries and tools that help you build robot applications."*[[https://www.ros.org/]](https://www.ros.org/)  

ROS helps to write easier and better working code for ExoMy and already has a lot of ready-to-use source code for all kinds of robotic applications.

The idea of ROS is to separate different functionalities in so called nodes and let them communicate over pre defined messages. A node can be written in one of the programming languages: C++ or Python, whereas all source code of ExoMy is written in Python.

# Setup

Required Parts:
- Computer with SD card reader
- Micro SD card (over 8GB)
- Raspberry Pi
- Monitor
- HDMI cable 
- Keyboard
- Mouse

Additional for Raspberry Pi 4:
- USB-C power supply
- HDMI to Micro HDMI adaptor

Additional for Raspberry Pi 3:
- Micro USB  power supply

## Flashing the Operating System
*Note: This section is a summarized version of the [official Raspberry Pi tutorial](https://www.raspberrypi.org/documentation/installation/installing-images/).*

The Raspberry Pi normally does not come with an operating system installed. The process of putting an operating system on a SD card for the Raspberry Pi, is called *flashing* and the file that contains the operating system is called an *image*.

Before you start, don't forget to check [the SD card requirements](https://www.raspberrypi.org/documentation/installation/sd-cards.md).
(ExoMy uses a 16GB SD card with the Raspberry Pi 4 Model B)

When ExoMy was created the Pi Imager tool was not yet available so, but it seems to be very handy. So you can follow either of the two options.

### Option 1: Pi Imager Tool
There is an official imaging tool for the Raspberry Pi, that will download the image and install it automatically to the SD card:
- Download the latest version of [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) and install it
- Connect an SD card reader with the SD card inside.
- Open Raspberry Pi Imager and choose the required OS from the list presented. Choose Raspberry Pi OS
- Choose the SD card you wish to write your image to.
- Review your selections and click 'WRITE' to begin writing data to the SD card.

### Option 2: balenaEtcher

Download the [Raspberry Pi OS (based on Debian Buster) with desktop](https://downloads.raspberrypi.org/raspbian_latest) image, which should be in the *`.zip`* format.

You will need to use an image writing tool to install the image you have downloaded on your SD card.

**balenaEtcher** is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users. balenaEtcher also supports writing images directly from the zip file, without any unzipping required. To write your image with balenaEtcher:

- Download the latest version of [balenaEtcher](https://www.balena.io/etcher/) and install it.
- Connect an SD card reader with the SD card inside.
- Open balenaEtcher and select from your hard drive the downloaded Raspberry Pi OS *`.zip`* file.
- Select the SD card you wish to write your image to.
- Review your selections and click 'Flash!' to begin writing data to the SD card.

## Configure Raspberry Pi
- Insert SD
- Connect HDMI cable
- Connect keyboard and mouse
- Connect power supply

Raspberry Pi will boot and you will see the desktop of Raspberry Pi OS, with a configuration dialog:

[[images/software_instructions/raspi_start.png]]

Follow the configuration steps:
- Set country/language
- Set Wifi
- Update software

Per default some functions of the Raspberry Pi are deactivated. To use them we have to activate them:

Go to Raspberry Pi Configurations:

[[images/software_instructions/raspiconfig.png]]

Change the Hostname and the Password:

[[images/software_instructions/raspiconfig_system.png]]

Enable Camera, SSH and I2C:

[[images/software_instructions/raspiconfig_interfaces.png]]

When clicking on OK you are asked to do a reboot.
The Raspberry Pi boot again and you come back to the desktop.

## Install Software
### OS update
Open a terminal with `ctrl + alt + t` or by clicking on the terminal symbol in the taskbar.

[[images/software_instructions/terminal.png]]

The terminal should show something like:
```bash
pi@exomy:~ $
```

Type following commands line by line and confirm every line with Enter. A lot should happen on the screen. The commands update all programs to the newest version. This may take a while. 
```bash
sudo apt-get update
sudo apt-get full-upgrade
```

### Install Docker
To install Docker run following commands, again one by one.
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker pi
sudo reboot now
```
[More information](https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script) on what is happening here.

Test the docker installation with:
```bash
docker run hello-world
```
The output should be as followed:

[[images/software_instructions/docker_hello_world.png]]

### Get Source Code
To get all the source code from GitHub run:
```bash
cd
git clone https://github.com/esa-prl/ExoMy_Software.git 
```  
This downloads the dockerfile in the folder and the code for the ROS package to the folder **`ExoMy_Software`**.
The docker file is located within **`ExoMy_Software/docker`**.

You can check that the cloning was successful by running `ls` in your terminal and checking if you see the folder. This lists all folders in your current directory.

### Setup Docker Image
Now that we downloaded our Dockerfile we can build our Docker image with:
```bash
docker build -t exomy ExoMy_Software/docker
```

This will create a Docker image called `exomy` from the provided `Dockerfile` in the `ExoMy_Software/docker` folder. This process may take a while.

Run the following command to check if the image creation was successful:
```bash
docker image ls
```
The output should look like this:

[[images/software_instructions/docker_image_ls.png]]

The image is now created but it first has to be started. Test that it starts correctly by running:
```bash
docker run -it -v $(pwd)/ExoMy_Software:/root/exomy_ws/src/exomy -p 8000:8000 -p 8080:8080 -p 9090:9090 --restart always --privileged --name exomy exomy autostart
```

If the output is as follows, then the software installation is complete.

### Run Docker Containers
Depending on the state of the project, different configurations of the docker container can be started.

**Config**

This configuration is used to run configuration scripts for the motors as described in the chapter [[final integration|Final-Integration#configure-motor-mapping]]

```bash
docker run -it -v $(pwd)/ExoMy_Software:/root/exomy_ws/src/exomy --rm --privileged --name exomy_motor_config exomy config
```

**ROS**

This configuration is used to start the container for development purposes. It installs the source code and sources the environment. You can make modifications to the code and run your custom launch files.

```bash
docker run -it -v $(pwd)/ExoMy_Software:/root/exomy_ws/src/exomy --rm --privileged --name exomy_ros exomy ros
```

**Autostart**

This configuration is used to autostart the software when ExoMy is switched on. ExoMy can then be controlled using the website or with a gamepad.

```bash
docker run -it -v $(pwd)/ExoMy_Software:/root/exomy_ws/src/exomy -p 8000:8000 -p 8080:8080 -p 9090:9090 --restart always --privileged --name exomy exomy autostart
```

# Additional Features
Some software features are not necessary to run ExoMy, but are a lot of fun.

## Setup Wifi Hosting
To control the Raspberry Pi over the web interface it can be connected to your Wifi and be reached over his ip-address. But if you are for example out of the reach of your home Wifi, the Raspberry Pi has the possibility to host its own Wifi you can connect to.

An extensive tutorial can be found [here](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md).

Follow the steps in the section "Setting up a Raspberry Pi as an access point in a standalone network (NAT)".

# Trouble Shooting
- The HDMI cable has to be connected to the Raspberry Pi before bootup in order for it to display the desktop.
- If you only see a rainbow colored screen, the Raspberry Pi got stuck in the boot process. Best option is to flash the SD card again.

## Useful Terminal Commands
| Command   | Description |
| -------   | ----------- |
| `rm [file name]`  | Removes the given file, add `-rf` to remove a folder |
| `cd [destination]`      | Changes to the given folder, leave destination empty to jump to root folder |
| `ls`      | Shows the files within the current folder. |


# Software Description
ExoMy's software uses the ROS framework to organize the different tasks of the robot in separate nodes. 
Each node runs on it's own, but can communicate with other nodes via messages, that are defined by their type and a topic name.
A node can publish a message on a specific topic and all nodes that subscribed on that topic, will receive the message. 
This architecture allows to separate code, while not loosing the overview and makes the adding of already written code of the Open Source ROS Community fairly easy. 
ExoMy only needed 3 newly created nodes, the rest of the functionality could be realized with standard ROS nodes.  
The following image shows how all the nodes and interfaces of ExoMy are orchestrated:

[[images/software_instructions/software_overview.pdf]]


<!-- TODO: picture of nodes and their communication and whether the node is self build or built-in ROS -->
