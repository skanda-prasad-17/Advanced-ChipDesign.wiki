# **Labs for CMOS Inverter NGSPICE Simulations**

### IO Placer Revision
OpenLANE configurations can be modified directly within the shell in real-time. By default, the IO Mode is set to random equidistant. However, if we need to adjust this setting, we can do so using the following command after the floorplan step:
`set ::env(FP_IO_MODE) 2`
Executing this command changes the IO [input-output] pin placement to a non-equidistant arrangement in Mode 2, deviating from the default Mode 1.

After making this change, we can rerun the floorplan stage and verify the new pin placement. In this mode, the pins will be arranged according to the Hungarian algorithm, meaning they will be stacked vertically.

***
### **SPICE Deck Creation for CMOS Inverter**
A SPICE deck defines the electrical connections within a circuit, specifying netlist details, input signals, and designated output tap points. It also includes the dimensions of various components. For instance, a typical PMOS transistor might have a width of 0.375 microns and a length of 0.25 microns.  

To ensure proper circuit performance, the PMOS is generally designed to be two to three times wider than the NMOS. This is due to the difference in mobility between charge carriers—PMOS transistors rely on slower-moving holes, whereas NMOS transistors use faster electrons. To balance signal transitions and reduce resistance, the PMOS width is increased accordingly.  

The next step involves defining and labeling the different circuit nodes.

![image](https://github.com/user-attachments/assets/0bba0f09-e6d2-40fb-81d2-5236e38222ae)

[IMAGE CREDITS - Github Repository by Ojasvi Shah]

The syntax of the SPICEdeck netlist PMOS and NMOS:
* Component name
* Drain 
* Gate
* Source 
* Substrate 
* Transistor type 
* W (width) 
* L (length) 

All the components are described on the basis of the nodes. 



