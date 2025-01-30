# Introduction to parts of the chip, RTL to GDSII Flow, open source EDA, Open Lane and 

**Package :** The "chip" we see on a circuit board is actually a __PACKAGE_ that protects the real chip inside_. This package has tiny wires that connect to the real chip (using _WIRE BOUND_), allowing it to communicate with the rest of the circuit. The packages have different versions and specifications.
   
![image](https://github.com/user-attachments/assets/5febc6d5-b457-40e6-9770-d99c9ea4ccf0)

_This is how the package looks like:_

![image](https://github.com/user-attachments/assets/4eadd30c-e50b-499a-a74a-25ac68ab53af)

_This is how the connection looks like:_

![image](https://github.com/user-attachments/assets/e4909fa5-6317-4a6e-8fa0-158b31ac3065)

### **Chip**
* **Pads -** All the _signals from the outside world to the chip pass in and out_ through special spots called pads.
* **Core -** This is where all the digital logic (gates) is located
* **Die -** The core and pads of a chip are part of the die, which is the basic manufacturing unit for semiconductor chips.
![image](https://github.com/user-attachments/assets/f62697da-3b49-4885-9567-4e047600c10f)

* The foundry is where the semiconductor chips are manufactured. The foundry IP is the intellectual property that is used to make the chips. The foundry IP is specific to the foundry and requires a specific level of intelligence to be produced. The repeatable digital logic blocks are called macros.

![image](https://github.com/user-attachments/assets/167fa352-4229-4a3b-941c-f5f677bbed4a)

***
### **RISC-V Instruction Set Architecture (ISA)**
* Imagine you want to give a computer a set of instructions. First, you write the instructions in a language the computer can understand, like C. Then,  a compiler translates the instructions into a simpler language called assembly language (in this case the RISC-V architecture). Finally, another program converts the assembly language into a binary code that the computer's hardware can directly execute. This process ensures that the computer can understand and carry out your instructions.
* Between the RISC-V architecture and the layout of the chip, there is another interface called the _Hardware Description Language (RTL)_ which describes the hardware. Thus, the RISC-V architecture must implemented using RTL (in this case - picorv 32). Finally, from the RTL to Layout it is a standard PnR or the RTL to GDSII flow.

![image](https://github.com/user-attachments/assets/6de84cc4-e1a0-470b-9e23-ffc0d92b4563)

For any application to run in a particular device, there is a certain flow which drives the process:
1. First, the application is fed to the system software or the Operation System whose output is small functions in C++, Java etc. 
2. The output of the Operating System is taken up the COMPILER which converts it into _specific instructions according to the chip present in the device_. The syntax of this is dependent on the architecture of the hardware. 
3. The output of the compiler is next given to the ASSEMBLER which converts those instructions to binary language. 
4. Finally, this is given to the chip which does the specific functions based on the instructions given to it. 

* _We need an RTL (Hardware Description Language)_ which understands the instruction and implements it. Then, this is synthesized into a netlist containing logic gates.

![image](https://github.com/user-attachments/assets/f9d82783-bfb1-4c0d-a28a-dccdf8175349)

_This is how the netlist looks like:_

![image](https://github.com/user-attachments/assets/1ee4bd75-da2f-48c4-9ee1-857d797a545b)


***
## **SoC Design Using OpenLANE**
_SoC(System-on-a-Chip) is a complete processing system contained in one package which has multiple processing parts_
_ASIC(Application Specific Integrated Circuits) combine several circuits into one chip. It is a SoC design._

For digital ASIC design, there are 3 essential components required:
1. RTL(Register Transfer Language) IP's
2. EDA Tools used for electronic design information
3. PDK - Process Design Kits

### **PDK (Process Design Kits)**
During earlier times, the design of an IC was tightly integrated with manufacturing processes available within each company i.e. there was no standard way of designing the chip. This was only until Lynn Conway and Carver Mead envisioned to separate design from technology. They created a structures design methodology based on the λ-based design rules and published the first VLSI book "Introduction to VLSI System" which started the VLSI education.
This methodology resulted in _**Pure Play Fabs**_ and _**Fabless**_ design companies. **The PDK became the interface between FAB and the designers.**








