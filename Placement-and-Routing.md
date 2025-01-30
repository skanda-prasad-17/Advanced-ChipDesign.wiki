# **1. Binding the netlist with physical cells**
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


### **Inputs for Cell Design Flow**


 

