

**reflow allows you to solder efficiently several Hirose Df 12 connectors to the EIB**

3 easy steps are necessary:
1. solder paste application
2. connector placement
3. solder reflow

* fixate the EIB board with magnets on a magnetic board, it must not move during the procedure
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/EIB_fixation.jpg" width="400">


* take a clean metal sheet frame mask (it has cutouts at the exact locations/distances of the gold areas on the EIB), cleaning can be done with isopropanol and compressed air
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/metalsheetframemask.jpg" width="400">


* align the metal sheet frame mask with the golden areas of the EIBs, fixate the metal sheet with magnets, it should not move
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/aligned_gold_mask.png" width="400">

* apply solder paste in the direction of the holes with a silicone spatula

_we use lead-free M8 no clean solder paste from AIM solder_

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/solder_paste_application.jpg" width="200">

* get rid of excess paste 
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/excessive_paste_removal.png" width="400">

* remove the EIB (which has now the solder paste applied) from the magnetic table and align the Hirose connectors under the microscope
* the two protruding small cylinders of the connector are inserted into the two orange marked holes on the EIB front side
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/Hirose_connector.png" width="200">
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/EIB_connector_insertion_points.png" width="400">



* put EIB board into a small oven that is connected to a Reflow Control Unit

_the reflow control unit is simply connected to the power plug of the small oven and has a temperature sensor which is placed in the oven_

_we use Reflow Controller V3 PRO from Beta LAYOUT_

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/reflow_control_unit.png" width="200">

<img src="https://github.com/MarcelMB/TetrODrive/blob/main/Parts%20list/Reflow/EIB_oven.jpg" width="300">


the heating and cooling steps are controlled automatically (just turn on the oven on maximum heat):
1. Pre-heat to 130 °C
2. Soak: heat up to 180 °C in 90 s (shortly before solder temperature)
3. Reflow: heat up to 235 °C for 140 s


* after cooling down, check for cross-links (by checking the resistance) between the golden pins on the Hirose DF 12
_only use EIB without any cross-links ( which might occur when reflow is performed wrong)_

* this illustration summarizes the reflow process:
<img src="https://github.com/MarcelMB/TetrODrive/blob/main/EIB_PCB/reflow_illustration.png" width="500">

Figure from [Development of an integrated reflow soldering control system using incremental hybrid process knowledge](https://doi.org/10.1016/j.eswa.2004.12.025)

