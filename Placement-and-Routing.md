# **1. Binding the netlist with physical cells**
Let us take a look at this circuit:

![image](https://github.com/user-attachments/assets/20e6a919-b448-4309-89e1-2f6ee4365555)

Here, we can see the gates with special shapes which defines its function. But the physical gates do not have such shapes. It is only a box which has got dimensions. Thus, the placement must include the dimension of these gates as well.  

![image](https://github.com/user-attachments/assets/fd209f28-dbde-4630-9f0c-11b5f27ba3ab)

If we put together all the gates as shown in the image above, it becomes the **Library.** The Library consists all the details related to the gates such as delays, width and height of each cell, required conditions etc. The library also has other options for the dimensions of the cells. It might be bigger size & less delay, a smaller size etc.

 

