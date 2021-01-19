Parts and material [list](https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/parts%20sheet.md) you can find here:

# Tetrodes

Tetrode twisting is explained in more detail in this [JOVE paper](https://www.jove.com/t/1098/micro-drive-array-for-chronic-in-vivo-recording-tetrode-assembly): Nguyen et al. Micro-drive Array for Chronic in vivo Recording: Tetrode Assembly. J. Vis. Exp. (26), e1098, doi:10.3791/1098 (2009)



<img src="https://github.com/open-ephys/twister/blob/master/images/twister.jpg" width="200">

[GitHub: Open Ephys tetrode twister](https://github.com/open-ephys/twister),  [Open Ephys webpage](https://open-ephys.org/twister)

We placed the twister on a movable table for easy height adjustments towards a custom-made fixation cross on the top to seperate the four wires.
A hook is fixed to the twister.

**pictures of cross and hock here**

* 40 cm tungsten wire
* twister settings: 80 forward, 20 backward
_settings differ depending on the length and the used material of the wires. Initially play around with the settings._
* after twisting but still clamped inside use a heat gun (220 degree celsius, might vary depending on insulation) from three different sides slowly (5 s) up and down, airflow output low, a few cm distance
* afterwards release tension by slowly lifting the table and cut tetrode at the side of the fixation cross
* handle tetrodes extremely careful, and only touch them with forceps at the ends which are cut away later, insulation can break very easily
* fixate each wire from the backside with a golden pin into the appropriate holes for one tetrode (indicated in figure for our EIB: 1-4, ..., 17-20,...)
_also check for cross-links, wire ends shouldn't touch each other_

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/EIB_circuit_back.png" width="200">

_backside of EIB_

# **EIB**

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/EIB_front_back.png" width="500">


* use the provided [designs files](https://github.com/MarcelMB/TetrODrive/tree/main/PCB) to order the EIB at some of the [proposed vendors](https://github.com/MarcelMB/TetrODrive/blob/main/PCB/PCB_EIB_vendors.md)
* we used a reflow soldering process to connect a male Hirose DF 12 connector to the EIBs
_you can use any other EIB, that do not need manual fixation of the connector, we would suggest a zero insertion force connector over an omnetics plug to minimize plugging force_

We included a short [reflow tutorial](https://github.com/MarcelMB/TetrODrive/wiki/Reflow-process-of-the-EIB) in case you want to use this process

* with all the tetrodes (up to 8) fixed on the EIB apply the silicone protective coating from the front and backside of the EIB to the golden pins 

* 



The intan headstage has an omnetics adapter. Therefore and we use an adapter to connect the Hirose DF 12 to the Intan headstage

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/intan_headstage.png" width="200">

Adapter to convert Hirose DF 12 to omnetics  Intan connection: make Foto




