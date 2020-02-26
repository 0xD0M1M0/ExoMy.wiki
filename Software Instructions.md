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

preferences->Configure-> SSH/I2C/Camera

## Setup Wifi hosting
To control the Raspberry Pi over the web interface it can be connected to your Wifi and be reached over his ip-address. But if you are for example out of the reach of your home Wifi, the Raspberry Pi has the possibility to host its own Wifi you can connect to.

An extensive tutorial can be found [here](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) 

Follow the steps in the section "Setting up a Raspberry Pi as an access point in a standalone network (NAT)"


# Software Description
TODO: picture of nodes and their communication and whether the node is self build or built-in ROS
