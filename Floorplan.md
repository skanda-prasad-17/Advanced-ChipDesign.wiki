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

This tells us that only 25% of the total area of the core has been utilized to place the netlist. Rest 75% can be utilized for other purposes such as to place other cells or for routing.
 
$Aspect$ $Ratio =$ $4$ $/$ $4$

= 1


***


# **Defining location of the Pre-Placed cells**

Let us consider an example of a combinational logic:

![image](https://github.com/user-attachments/assets/dddd6d4a-a970-4bda-9449-ccc33e7d01ff)

Let us take the logic and separate it into two parts:

![image](https://github.com/user-attachments/assets/b3a009bb-2c6e-4560-be89-b9aecab686cb)

As we separate them, they become into two blocks:

![image](https://github.com/user-attachments/assets/54be7228-d8f4-4e6f-ad81-1cd3602ef086)

Let us extend the IO (Input Output) pins:

![image](https://github.com/user-attachments/assets/fbfc7371-4959-4ee1-a37a-6840b703718a)

Then, let us make them into two different modules i.e. black boxing them

![image](https://github.com/user-attachments/assets/c1254892-91f5-4305-ae20-0595dbecc6e9)

Then, we will separate the black boxes to form two different IP's

![image](https://github.com/user-attachments/assets/3596e0a9-d8b7-48d6-8571-03ce1dd364e4)

* The advantage of doing this is that we can use the same module to implement various functions. The module is only placed once and the functions it can do will be many. Some popular examples of these are the **memory, clock gating, comparator etc.** 
* Arrangement of these IP's is called as _**Floor Planning**_
* These IP's or blocks are placed in the cell even before automated placement and routing. Hence, they are called as _pre placed cells._
* The automated placement and routing won't be able to change the pre placed cells and will only fix the position of other logic cells onto the chip.

To define the location of pre placed cells:
* We must have a design background where the the location of input and output pins are defined. 
* It also depends on where the major communication takes place within the cells. If it majorly input pins, they are placed close to the input pins and if output - they are placed near the output pins.

![image](https://github.com/user-attachments/assets/4aa9edb8-a077-48cb-b322-418df36a39ff)

* **Decoupling Capacitors** - When the output of any gate switches from logic 0 to logic 1, there is an amount of certain electricity to be passed to the output. Thus, there are capacitors placed which gets charged when the logic changes from 0 to 1. So, the charged capacitor represents logic 1. The sufficient electricity will be passed from the input from the power source. 
* When the logic changes from 1 to 0, the capacitor gets discharged.
* But in the real world, there is a change in how this works. The electricity from the power source goes to the logic through physical wires. But these physical wires show natural resistance to the electricity and there is a drop in the voltage. 
* The **NOISE MARGIN SUMMARY** defines bumps as regions where we can guarantee the switch of logic. 

![image](https://github.com/user-attachments/assets/c9d81fe4-a09c-4710-8446-8ed385b0b868)

* The first bump is the zone where the logic will be 1 under the any circumstances.
* The second bump is a gray area where we cannot guarantee the change of logic i.e. it can change either to 0 or 1.
* Here is where the **decoupling capacitor** plays a huge role. It is charged with the same amount of voltage as the power source and is placed near the circuit. Whenever there is a switching activity in the circuit, the decoupling capacitor gives out the electricity. Since it is placed near the circuit, there is no major drop in the voltage. 

These decoupling capacitors are placed near the pre placed cells:

![image](https://github.com/user-attachments/assets/e748d830-244b-4845-babb-2cb60ad97935)

### **Need of multiple power supply (power mesh)**
* Let us take an instance of 16 bit bus in a circuit. There are lots of switching happening together at the same time. Let us imagine that some pins switch from logic 1 to logic 0 causing a discharge from the capacitors. We can observe a voltage bump in the noise margin.
* At the same time, let us consider that some pins switch from logic 0 to logic 1 and there an increased demand for electricity. We can observe a voltage droop in the noise margin.
* To solve this issue, we need multiple power supplies with both ports - Vcc and Gnd. Thus, we form a power mesh. The circuit will tap the electricity for any switching from the nearest power source.  

![image](https://github.com/user-attachments/assets/5d6f245c-0358-40f7-94a0-7588ac73fb04)

Now, let us take up this example:

![image](https://github.com/user-attachments/assets/b7825161-f3d8-4da5-8015-0b30768a8587)

We will be placing the cells nearest to their input pins which will result in:

![image](https://github.com/user-attachments/assets/2f8f4f1b-a65e-480a-b06f-54dcdbb3cd09)

The placement of pins is random and specific to the chip and its design. Next, we must ensure that the automatic placement tool doesn't alter or place any cells in the location of the pins.

![image](https://github.com/user-attachments/assets/e138b75c-961b-479a-916c-51e9a55dc3ca)

Now, the floor planning is ready for placement and routing step. 


***


### **Input for Cell design Flow**

Let us consider this circuit:

![image](https://github.com/user-attachments/assets/c08efd0e-c470-4818-b18e-e6171a1b4de0)

This is the logically routed synthesis. The logic gates, flip flops and buffer are called the standard cells. The standard cells are a part of the **Library** i.e. they are defined in the library. 
