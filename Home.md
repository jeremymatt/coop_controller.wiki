This page provides an overview of the coop door controller hardware. The Raspberry Pi and electronics are in the enclosure box.  A separate marine deep-cycle battery powers the system; the battery is kept charged with a battery maintainer.  The linear actuator opens and closes the door.  The slip connection prevents damage if the door becomes stuck and allows failure in a safe manner (e.g., it prevents broken hardware or the door from dropping on a chicken). The magnetic reed switches are used to sense if the door is fully opened or closed.  

# Additional Details:
1. [Menu Options](https://github.com/jeremymatt/coop_controller/wiki/Menu-Options)  
1. [Door & Slip Connection Overview](https://github.com/jeremymatt/coop_controller/wiki/Door-design) 
1. [Linear Actuator and Light Control Circuit Wiring Diagram & Pinout](https://github.com/jeremymatt/coop_controller/wiki/Control-circuit-wiring-diagram-&-pinout) 

# Overview Images  
![image](https://github.com/jeremymatt/coop_controller/assets/32210294/697f04ab-b5e7-4ace-b8d1-805faf4c1921)

Closeup of the enclosure, display, and manual controls:  
![image](https://github.com/jeremymatt/coop_controller/assets/32210294/13a65578-45b9-4e9a-92a6-ba7c0b1ae527)


Interior of the enclosure:  
![image](https://github.com/jeremymatt/coop_controller/assets/32210294/762c4e64-1eed-4855-a605-90afe6dada82)

ToDo list:
1. When the electric fencer is operating, the controller occasionally thinks that both the door switches are closed simultaneously and enters an error state.  I suspect that this is due to EMF from the fencer voltage spikes but have yet to determine a solution.