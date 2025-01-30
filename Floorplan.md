# **Width and Height of Core and Die**

* Let us consider a basic netlist with two flip flops and a combinational logic between them:
![image](https://github.com/user-attachments/assets/e6383530-719d-4ae6-a188-87cc9c09504a)

Here, there are:
* Two flip flops (FF) - the Launch Flop and the Capture Flop
* A1, O1 - Standard Cells (AND, OR, INVERTER)
* _Note - A "netlist" describes the connectivity of an electronic design_

When we refer to the width and height - **we refer to the dimensions of the logic gates**which in this case is the AND gate, OR gate and the two flip flops. 

![Screenshot (5)](https://github.com/user-attachments/assets/a323b7f7-8fd9-40bf-9c65-ffb15792a97c)

_Note - In this case, we will only consider the dimensions of the standard cells and not the wires._
Let us assume the dimensions of the standard cells:
* Let the height and width be 1 unit each
* thus, the area will be 1 sq unit

![image](https://github.com/user-attachments/assets/70e4e4f1-f2ba-47c4-a75e-48b2098b4670)

Let us assume the same area for Flip Flops also.

![image](https://github.com/user-attachments/assets/6acbb307-67ff-4f74-ab06-25e946f9df75)

Now, considering the netlist and area - we can find out the total area occupied on a Silicon Wafer.

_We will be removing all the wires and bring all the standard cells and flip flops together_

![image](https://github.com/user-attachments/assets/e18cd42e-2d18-4ffc-8cd7-117e8cb95a76)

Considering the dimensions, the total area will be 4 sq units
This is how a Silicon Wafer looks like where we will be placing our logic:

![image](https://github.com/user-attachments/assets/8b2ff6f1-cd4e-4c8c-b2ef-4b1da6d627e1)

Each square consists of the core and die. The outer square is the die and the core in enclosed within the die. **Core** is the place where the circuit is built and it won't exceed the die. 
Let us place the standard cells and flip flops inside the core. Let us assume that it fits perfectly in the core such that there is no more space left. **This is termed as 100% Utilization.**

$Utilization$ $Factor =$ $Area$  $occupied$  $by$ $the$  $Netlist$ $/$ $Total$  $Area$  $of$  $the$  $core$

In this case:

$Utilization$ $Factor =$ $2 * 2$ $sq$ $units$ $/$ $2 * 2$ $sq$ $units$

$=$ $4$ $/$ $4$

$=$ $1$

If the Utilization is 100%, we cannot add anything more. But in practical situations, 100% utilization is not practiced. Industry standards are around 50% - 60%. 

$Aspect$ $Ratio =$ $Height$ $/$ $Width$

In this case, the aspect ratio is 1.

_Wherever the Aspect Ratio is '1', it signifies that the chip is in a square shape. If it is other than 1, it signifies that it is in rectangle shape._

Let us consider another example:
* Let the dimensions of the core be 4*4

![image](https://github.com/user-attachments/assets/cffedbad-ce81-4519-ac40-b5abcc7e1ad6)

* Let the dimensions of the netlist be 2*2

![image](https://github.com/user-attachments/assets/bef15a61-0f20-49c3-bd62-3e4cfc8b43b1)

Let us calculate the Utilization factor and the Aspect Ratio

![image](https://github.com/user-attachments/assets/67d19f0a-31b4-4151-8599-03d678a42b3a)

$Utilization$ $Factor =$ $2 * 2$ $Sq$ $units$ $/$ $4 * 4$ $Sq$ $units$

= $4$ $Sq$ $units$ $/$ $16$ $Sq$ $units$

= $0.25$





