# Overview
[[images/software/architecture_overview.svg]]
All the software of ExoMy runs on a Raspberry Pi with the standard Raspbian operating system and should be independent of the used versions. To realize that a software called Docker is used, that runs an Ubuntu operating system with the ROS framework. The code in the end is mainly written in Python.

## RaspberryPi and Raspbian
The original ExoMy uses a Raspberry Pi 4 Model B with the image "Raspbian Buster with desktop". At the time of creation this was the newest Raspberry Pi model and had some advantageous properties like:
- On-board Wi-fi and Bluetooth
- USB-C power supply
- Powerful processor

Since Raspbian is the official OS of the raspberry Pi it supports the most features of the hardware. The desktop version helps users that are not familiar with command lines yet.

More information about the Raspberry Pi can be found [here](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) and about Raspbian [here](https://www.raspberrypi.org/documentation/raspbian/).
## Docker
Docker is a software that virtualizes an operating system in a defined configuration and therefore ensures always the same system setup for the ExoMy code to run.

Since Docker is a widely used software tool, plenty of [tutorials](https://www.docker.com/get-started) and [descriptions](https://www.docker.com/resources/what-container) can be found online.

## ROS
"The Robot Operating System (ROS) is a set of software libraries and tools that help you build robot applications."[[https://www.ros.org/]](https://www.ros.org/)  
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
- HDMI to Mini HDMI adaptor

Additional for Raspberry Pi 3:
- Micro USB  power supply

## Flashing the Operating System
*Note: This section is a summarized version of the [official Raspberry Pi tutorial](https://www.raspberrypi.org/documentation/installation/installing-images/).*

The Raspberry Pi normally does not come with an operating system installed. The process of putting an operating system on a SD card for the Raspberry Pi, is called *flashing* and the file that contains the operating system is called an *image*.


  
Before you start, don't forget to check [the SD card requirements](https://www.raspberrypi.org/documentation/installation/sd-cards.md).
(ExoMy uses a 16GB SD card with the Raspberry Pi 4 Model B)

Download the [Raspbian Buster with desktop](https://downloads.raspberrypi.org/raspbian_latest) image, which should be in the `.zip` format.

You will need to use an image writing tool to install the image you have downloaded on your SD card.

**balenaEtcher** is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users. balenaEtcher also supports writing images directly from the zip file, without any unzipping required. To write your image with balenaEtcher:

- Download the latest version of [balenaEtcher](https://www.balena.io/etcher/) and install it.
- Connect an SD card reader with the SD card inside.
- Open balenaEtcher and select from your hard drive the downloaded Raspbian `.zip` file.
- Select the SD card you wish to write your image to.
- Review your selections and click 'Flash!' to begin writing data to the SD card.

## Configure Raspberry Pi
- Insert SD
- Connect HDMI cable
- Connect keyboard and mouse
- Connect power supply

Raspberry Pi will boot and you will see the desktop of Raspbian:
TODO: include image of desktop

Follow the configuration steps:
- Set country/language
- Set Wifi
- Update software

Per default some functions of the Raspberry Pi are deactivated. To use them we first have to activate them:

preferences->Configure-> SSH/I2C/Camera
change hostname
You are asked to do a reboot.

## Install Software
### OS update
Open terminal with `ctrl + alt + t` or by clicking on the terminal symbol on the desktop.
ToDO: Add picture of terminal symbol

Run:  
```bash
sudo apt-get update
sudo apt-get full-upgrade
```

This will update all programs to the newest version. This may take a while.


### Install Docker
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker pi
sudo reboot now
```
[More information](https://docs.docker.com/install/linux/docker-ce/debian/#install-using-the-convenience-script)

Test the docker installation with:
```bash
docker run hello-world
```
### Get source code
First we need to get all the source code from GitHub:
```bash
git clone https://github.com/esa-prl/ExoMy_Docker.git 
git clone https://github.com/esa-prl/ExoMy_Software.git 
```  
This downloads the required Dockerfile and the ROS package.

TODO: Image of file system
### Setup docker container

```bash
docker build -t exomy Exomy_Docker
```

This will create a docker image called `exomy` from the provided `Dockerfile` in the `Exomy_Docker` folder. This process may take a while.

```bash
docker run -it -p 8000:8000 -p 8080:8080 -p 9090:9090 --restart always --privileged --name exomy exomy
```
## Setup Wifi hosting
To control the Raspberry Pi over the web interface it can be connected to your Wifi and be reached over his ip-address. But if you are for example out of the reach of your home Wifi, the Raspberry Pi has the possibility to host its own Wifi you can connect to.

An extensive tutorial can be found [here](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) 

Follow the steps in the section "Setting up a Raspberry Pi as an access point in a standalone network (NAT)"

## Trouble Shooting
If you only see a rainbow colored screen, the Raspberry Pi got stuck in the boot process. Best option is to flash the SD card again.


# Software Description
TODO: picture of nodes and their communication and whether the node is self build or built-in ROS
