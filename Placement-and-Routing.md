Let us take a look at this circuit:

![image](https://github.com/user-attachments/assets/20e6a919-b448-4309-89e1-2f6ee4365555)

Here, we can see the gates with special shapes which defines its function. But the physical gates do not have such shapes. It is only a box which has got dimensions. Thus, the placement must include the dimension of these gates as well.  

![image](https://github.com/user-attachments/assets/fd209f28-dbde-4630-9f0c-11b5f27ba3ab)

If we put together all the gates as shown in the image above, it becomes the **Library.** The Library consists all the details related to the gates such as delays, width and height of each cell, required conditions etc. The library also has other options for the dimensions of the cells with the same functionality and lesser resistance. 

Once the gates have been given the specific dimensions, the next step is to place the netlist in the floorplan:

![image](https://github.com/user-attachments/assets/cf305476-3579-4d59-8b24-0527c6afce62)

There are a few things to notice regarding the above image:
* Considering the IO pins of all FF1 and FF2  flip flops, the positions of them on the chip is decided.
* The design should be in such a way that maximum delay must be tried to reduce. In the case Blue and Green Flip Flops and logic, the delay has been reduced to its best with the prevailing conditions (pre-placed cells, IO pins of all the four flip flops)

### **Placement Optimization:**
In this step, we will calculate the length of the wires required to connect the different parts of the circuit. If the wires are too long, the signal may weaken and become distorted. To prevent this, we will install repeaters along the wire. Repeaters are devices that amplify the signal and restore it to its original strength. Calculating all those, the circuit can be placed as :

![image](https://github.com/user-attachments/assets/59d4b168-b10a-4956-b351-9b25ff92ad5f)
 [IMAGE CREDITS - https://github.com/ojasvi-shah/Advanced-Physical-Design-Using-OpenLANE--Ojasvi-Shah/blob/main/DAY%202.md (Github Repository by Ojaswi Shah)]


***


## **Inputs for Cell Design Flow**
Let us take a look at this circuit:

![image](https://github.com/user-attachments/assets/c08efd0e-c470-4818-b18e-e6171a1b4de0)

All the logic gates, flip flops, and buffers are known as the standard cells. These standard cells are sourced from the library i.e. they are defined in the library. There are different cells with different functionality, different sizes of the same cells and also different voltage of the same cells. 

The cell design flow has got 3 major parts:
1. Inputs
2. Design Steps
3. Output

### **Inputs**

![image](https://github.com/user-attachments/assets/df3ad3c9-b67a-4908-87b4-c9d9204a5875)

* The inputs consist of the PDK files with the actual layout of the cell with its dimensions. 
* These are provided by the foundry. If the specs do not match, the foundry won't be able to fabricate them. 
* The DRC and LVS rules are certain rules describes in the description language in the form of codes. 
* The SPICE model defines the thresh-hold voltage using the equation. They are also referred to as SIPCE model parameters. 
* Libraries and user defined specifications refer to things such as cell height (spacing between power bar and ground bar), supply voltage, metal layers, pin locations, gate length etc.

## **Design**
Design involves three steps:
### 1. Circuit Design
Circuit design typically involves implementing the function model the PMOS and NMOS according to the library. 
### 2. Layout design
Implementing PMOS and NMOS onto the layout is the layout design process. Then, we must take out the PMOS and NMOS network graph out of it. Then we make a stick diagram based on the circuit connection. Next, we have to convert the stick diagram into a layout. After this, we have a cell width and cell height with all the specs. Output of the Layout will be the GDSII, LEF and extracted SIPCE netlist.

![image](https://github.com/user-attachments/assets/5729d6e7-9d5b-4567-9995-eac08c92c02e)

### 3. Characterization
**Steps of Characterization Flow:**  

1. **Parsing SPICE Module Files** – The characterization process begins with reading the SPICE module files.  
2. **Processing Extracted Netlist** – The netlist extracted by SPICE is then analyzed.  
3. **Identifying Buffer Behavior** – The software identifies and understands the behavior of buffers.  
4. **Interpreting Subcircuits** – Subcircuits within the design are recognized and processed.  
5. **Connecting Required Power Sources** – Necessary power sources are attached to the circuit.  
6. **Applying Input Stimuli** – Appropriate input signals are applied for characterization.  
7. **Adding Output Capacitance** – The required output capacitance is provided.  
8. **Including Simulation Commands** – Essential simulation commands are incorporated.  

These steps are fed into the characterization tool, **GUNA**, using a configuration file. The tool then generates timing, noise, and power models, which are output in the form of **.lib** files.

![image](https://github.com/user-attachments/assets/a921dc5c-c9b1-4039-9c1f-1787c9f14796)

Here, the red line is output of first inverter and blue is output of second inverter.

![image](https://github.com/user-attachments/assets/4b811ceb-a6b4-4577-8de2-44711b84f47b)
[IMAGE CREADIT - Github Repository by Ojaswi Shah]

![image](https://github.com/user-attachments/assets/49fef30a-d39b-4eba-b372-b4c549531b84)
[IMAGE CREADIT - Github Repository by Ojaswi Shah]

![image](https://github.com/user-attachments/assets/8cf52788-5a98-4ff9-9676-3134260097e6)
[IMAGE CREADIT - Github Repository by Ojaswi Shah]

### General Timing Characterization Parameters  

**Timing Threshold Definitions:**  

In this section, we discuss the meaning and interpretation of the various **.lib** files generated by **GUNA**. To illustrate these concepts, we will use a sample circuit as an example.  

**Propagation Delay and Transition Time:**  

**Propagation delay** is determined using the formula:  

_Propagation Delay = time(out\_x\_thr) - time(in\_x\_thr)_


A negative propagation delay can lead to unexpected behavior, as it would mean the output is produced before the input. Therefore, selecting appropriate threshold values is crucial. Typically, the **delay threshold** is set at **50%**, while the **slew rate threshold** falls within the **20%-80%** range.  

**Transition time** is computed as:  

_Transition Time = time(slew\_high\_x\_thr) - time(slew\_low\_x\_thr)_

![image](https://github.com/user-attachments/assets/607a0e95-ca3a-4ff8-96f0-9211f3fa8e28)


The output of all the processes is the CDL (Circuit Description language).  




 

