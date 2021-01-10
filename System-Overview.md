
# System Overview

ExoMy is a 3D printed rover, designed as a low-cost robot platform for hobbyists, educators and researchers. All hardware and software is Open Source and was designed with ease-of-use and reliability in mind.

<img src="https://github.com/esa-prl/ExoMy/wiki/images/beauty_shots/edu_assembly/DSC05713.jpg" width="600">

<img src="https://github.com/esa-prl/ExoMy/wiki/images/system_overview/specs.png" width="600">

The rover design is inspired by the ExoMars rover Rosalind Franklin and mimics it's most characteristic features. 

<img src="https://github.com/esa-prl/ExoMy/wiki/images/system_overview/feature_comparison.png" width="600">

The appearance of ExoMy can easily be customised, making it an interactive robotic platform for kids and adults alike.

[[/gifs/system_overview/hats.gif]]

# Build ExoMy

ExoMy features only off-the-shelve components, with a Raspberry Pi as it's brain. Six steerable wheels allow ExoMy to navigate through rough terrain. A camera allows remote controlling, or the implementation of vision based algorithms.

<img src="https://github.com/esa-prl/ExoMy/wiki/images/system_overview/Annotated_Cut.png" width="600">


The cost of ExoMy can range from 250€ to 500€, depending on which components are already owned and which supplier is used.

<img src="https://github.com/esa-prl/ExoMy/wiki/images/system_overview/effort.png" width="600">

<img src="https://github.com/esa-prl/ExoMy/wiki/images/system_overview/table.PNG" width="600">

## Control ExoMy

Control ExoMy using a gamepad or a dedicated web interface running on a smartphone, laptop or tablet.

[[/images/system_overview/gamepad.png]]

[[/images/system_overview/web_gui.png]]

ExoMy is running ROS within a Ubuntu Docker running on the Raspberry Pi.

[[/images/software_instructions/architecture_overview.png]]

## ExoMy in Action

[[/gifs/system_overview/slab.gif]]

[[/gifs/system_overview/two_stone.gif]]


### Ackermann
[[/gifs/system_overview/ackermann.gif]]


### Spot Turn
[[/gifs/system_overview/spot_turn.gif]]


### Crabbing
[[/gifs/system_overview/crabbing.gif]]