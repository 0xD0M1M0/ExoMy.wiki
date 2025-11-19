# Overview
[[images/software_instructions/architecture_overview.png]]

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
The commands needed for ExoMy are listed here, but a more detailed description can be found under [Docker Tutorial](Docker-Tutorial).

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

### Option 1: Pi Imager Tool (recommended)
There is an official imaging tool for the Raspberry Pi, that will download the image and install it automatically to the SD card:
- Download the latest version of [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and install it
- Connect an SD card reader with the SD card inside.
- Open Raspberry Pi Imager, choose your Raspberry Pi Model (currently tested and supported is "Raspberry 4" (B)) and choose the required OS from the list presented. Choose "**Raspberry Pi OS (64-bit)**"
- Choose the SD card you wish to write your image to.
- Review your selections and click 'NEXT'
- In a pop-up you will be asked if you want to configure some settings. Please choose "EDIT SETTINGS" and set the following values:
> In the tab "GENERAL" set:
> * Hostname: exomy
> * Username: pi
> * Password: your_own_save_password
> * Configure Wireless LAN: Here you select your WLAN-Name (SSID) and set your WLAN-Password. Choose your "Wireless LAN country" by selecting your two letter country code.
> * Set your locale settings (timezone and keyboard)
- Change to the tab "SERVICES"
> * select "Enable SSH" and "use password authentication"
- Click "SAVE"
- Then, click Yes to apply OS customisation settings when you write the image to the storage device.
- Finally, respond Yes to the "Are you sure you want to continue?" popup to begin writing data to the storage device.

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

Raspberry Pi will boot and you will see the desktop of Raspberry Pi OS, with a configuration dialog (depending if you already set your settings with the "Raspberry Pi Imager" you might need to set less):

[[images/software_instructions/raspi_start.png]]

Follow the configuration steps in the installation wizard:
- Set country/language/timezone
- Set username and password (recommended username: pi)
- Set up screen (usually no changes necessary)
- Set WiFi
- Update software (can easily take more than 30 minutes)

Per default some functions of the Raspberry Pi are deactivated. To use them we have to activate them:

Go to Raspberry Pi Configurations:

[[images/software_instructions/raspiconfig.png]]

Change the Hostname and the Password (if not customized already during the inital installation wizard):

[[images/software_instructions/raspiconfig_system.png]]

Enable SSH and I2C:

[[images/software_instructions/raspiconfig_interfaces.png]]

You can alternatively enable SSH and I2C later in the terminal.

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

You might experience an update error like this:
```bash
N: Repository 'http://deb.debian.org/debian trixie InRelease' changed its 'Version' value from '13.1' to '13.2'
N: Repository 'http://archive.raspberrypi.com/debian trixie InRelease' changed its 'Suite' value from 'testing' to 'stable'
```

Just run the following command an try again:
```bash
sudo apt-get --allow-releaseinfo-change update
```

Be sure to reboot your Raspberry Pi after the upgrade. This can be done over the menu in the top left corner, or by typing `sudo reboot` in the terminal.

### Enable Camera Support
The Robot Operating System (ROS) requires a legacy camera mode. In the 64-bit "Bookworm" version, the manual option to activate the legacy mode was removed. Therefore we need to activate it manually.

Open a terminal with `ctrl + alt + t` or by clicking on the terminal symbol in the taskbar.

The terminal should show something like:
```bash
pi@exomy:~ $
```

Type following command and confirm the line with Enter.
 
```bash
sudo sed -i '/camera_auto_detect=1/s/^/#/' /boot/firmware/config.txt && sudo sed -i '/camera_auto_detect=1/{s/.*/&\nstart_x=1\ngpu_mem=128/}' /boot/firmware/config.txt
```

Be sure to reboot your Raspberry Pi after this step (if you continue with the docker installation, the reboot can be done afterwards). The reboot can be done over the menu in the top left corner, or by typing `sudo reboot` in the terminal.

To verify if the settings are working (after the reboot), open the terminal and type:

```bash
vcgencmd get_camera
```

You should get a result like: supported=1 detected=1, libcamera interfaces=0

Now would be a good time (if you have not done so on the graphical interface) to enable SSH and I2C by running:

```bash
sudo raspi-config
```

- Go to Interface Options and enable:
- I1 SSH
- I3 I2C

Be sure to reboot your Raspberry Pi after this step (if you continue with the docker installation, the reboot can be done afterwards). The reboot can be done over the menu in the top left corner, or by typing `sudo reboot` in the terminal.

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
Navigate to your home folder with:
```bash
cd
```

To get all the source code from GitHub run:
```bash
git clone https://github.com/0xD0M1M0/ExoMy_Software.git ~/ExoMy_Software
```  
You can check that the cloning was successful by running `ls` in your terminal, which lists all folders in the current directory.
You should see a folder called **`ExoMy_Software`**.


<!-- ### Setup Docker Image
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

If the output is as follows, then the software installation is complete. -->

### Run Docker Containers
We provide a shell script called `run_exomy.sh` in the **`Exomy_Software/docker`** folder, to make the use of the docker containers a bit easier.
If you want to know more about the specific commands used, you can check out the `run_exomy.sh` with a text editor and have a look at the [Docker Tutorial](Docker-Tutorial).

To see the different options of the script use:
```bash
sh ~/ExoMy_Software/docker/run_exomy.sh -h
```

Or if you are already in the **`Exomy_Software/docker`** folder:
```bash
sh run_exomy.sh -h
```

Depending on the state of the project, different configurations of the docker container are used:

**Config**

This configuration is used to run configuration scripts for the motors as described in the chapter [[final integration|Final-Integration#configure-motor-mapping]]

```bash
sh ~/ExoMy_Software/docker/run_exomy.sh -c
```

**Devel**

This configuration is used to start the container for development purposes. It installs the source code and sources the environment. You can make modifications to the code and run your custom launch files.

```bash
sh ~/ExoMy_Software/docker/run_exomy.sh -d
```

**Autostart**

This configuration is used to autostart the software when ExoMy is switched on. ExoMy can then be controlled using the website or with a gamepad.

```bash
sh ~/ExoMy_Software/docker/run_exomy.sh -a
```

**Stop Autostart**
This configuration is used to stop the autostart docker container.

```bash
sh ~/ExoMy_Software/docker/run_exomy.sh -s
```

# Additional Features
Some software features are not necessary to run ExoMy, but are a lot of fun.

## Setup Wifi Hosting
To control the Raspberry Pi over the web interface it can be connected to your Wifi and be reached over his ip-address. But if you are for example out of the reach of your home Wifi, the Raspberry Pi has the possibility to host its own Wifi you can connect to.

An extensive tutorial can be found [here](https://www.raspberrypi.com/documentation/computers/configuration.html#setting-up-a-bridged-wireless-access-point).

# Software Description
ExoMy's software uses the ROS framework to organize the different tasks of the robot in separate nodes. 
Each node runs on it's own, but can communicate with other nodes via messages, that are defined by their type and a topic name.
A node can publish a message on a specific topic and all nodes that subscribed on that topic, will receive the message. 
This architecture allows to separate code, while not loosing the overview and makes the adding of already written code of the Open Source ROS Community fairly easy. 
ExoMy only needed 3 newly created nodes, the rest of the functionality could be realized with standard ROS nodes.  
The following image shows how all the nodes and interfaces of ExoMy are orchestrated:

[[images/software_instructions/software_overview.png]]