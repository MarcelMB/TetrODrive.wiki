Parts and material [list](https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/parts%20sheet.md) you can find here:

# Tetrodes

Tetrode twisting is explained in more detail in this [JOVE paper](https://www.jove.com/t/1098/micro-drive-array-for-chronic-in-vivo-recording-tetrode-assembly): Nguyen et al. Micro-drive Array for Chronic in vivo Recording: Tetrode Assembly. J. Vis. Exp. (26), e1098, doi:10.3791/1098 (2009)



<img src="https://github.com/open-ephys/twister/blob/master/images/twister.jpg" width="200">

[GitHub: Open Ephys tetrode twister](https://github.com/open-ephys/twister),  [Open Ephys webpage](https://open-ephys.org/twister)

We placed the twister on a movable table for easy height adjustments towards a custom-made fixation cross on the top to seperate the four wires.
A hook is fixed to the twister.

**pictures of cross and hock here**

* 40 cm tungsten wire
* twister settings: 80 foward, 20 backwards
_settings differ depending on length and the used material of the wires. Initially play around with the settings._
* after twisting but still clamped inside use heat gun (220 degree celsius, might vary depending on insulation) from three different sides slowly (5 s) up and down, air flow output low, a few cm distance
* afterwards release tension by slwoly lifting the table and cut tetrode at the side of the fixation cross
* handle tetrodes extremly careful, and only touch them with tweezer at the ends which are cut away later, insulation can break very easily
* fixate each wire from the backside with a golden pin into the appropiate holes for one tetrode (indicated in figure for our EIB: 1-4, ..., 17-20,...)

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/EIB_circuit_back.png" width="200">

_backside of EIB_

# **EIB**

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/EIB_front_back.png" width="500">


* use the provided [designs files](https://github.com/MarcelMB/TetrODrive/tree/main/PCB) to order the EIB at some of the [proposed vendors](https://github.com/MarcelMB/TetrODrive/blob/main/PCB/PCB_EIB_vendors.md)
* we used a reflow soldering process to connect a male Hirose DF 12 connector to the EIBs
_you can use any other EIB, that does not need manual fixation of the connector, we would suggest a zero insertion force connector over a omnetics plug to minimize plugging force_

_reflow allows you to solder efficiently several connectors to the EIB_
pictures explain the general workflow **add pictures**
* fixate EIBs with magnets on a board, they should not be moveable during the reflow process
* align a metal sheet frame mask to see the golden parts of the EIB and also fixate with magnets
* apply solder paste and get rid of excess paste with silicone spatula
* take EIBs out and align connectors under the microcope
* put EIB board into an small oven
_we use a controller, which controls the heating and cooling steps automatically: name and steps XXXX_
* check for cross links (by checking the resistance) between the golden pins on the Hirose DF 12
_only use EIb without any cross links that might occur when reflow is performed wrong_


<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/reflow_illustration.png" width="500">

Figure from [Development of an integrated reflow soldering control system using incremental hybrid process knowledge](https://doi.org/10.1016/j.eswa.2004.12.025)

Adapter to convert Hirose DF 12 to omnetics  Intan connection: make Foto