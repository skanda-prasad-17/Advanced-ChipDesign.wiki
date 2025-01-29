# Advanced Chip Design

**Package :** The "chip" we see on a circuit board is actually a __PACKAGE_ that protects the real chip inside_. This package has tiny wires that connect to the real chip (using _WIRE BOUND_), allowing it to communicate with the rest of the circuit. The packages have different versions and specifications.
   
![image](https://github.com/user-attachments/assets/5febc6d5-b457-40e6-9770-d99c9ea4ccf0)

_This is how the package looks like:_

![Screenshot (4)](https://github.com/user-attachments/assets/b298e3f1-4442-40ff-abe7-3e22e9d05696)

_This is how the connection looks like:_

![image](https://github.com/user-attachments/assets/729baef7-6b32-4687-8a84-897e0034dbed)

### **Chip**
* **Pads -** All the _signals from the outside world to the chip pass in and out_ through special spots called pads.
* **Core -** This is where all the digital logic (gates) is located
* **Die -** The core and pads of a chip are part of the die, which is the basic manufacturing unit for semiconductor chips.
![image](https://github.com/user-attachments/assets/29117eb7-f0e3-4714-b45d-d34fc0ee5c93)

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








