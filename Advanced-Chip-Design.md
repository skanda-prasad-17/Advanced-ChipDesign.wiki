# Introduction to parts of the chip, RTL to GDSII Flow, open source EDA, Open Lane 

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

Here is the restructured and refined version of your content:  

---

### **The Rise of Open-Source PDKs & The 130nm Misconception**  

Until June 2020, **no open-source Process Design Kit (PDK) data** was available, making **open-source ASIC design infeasible**. However, this changed when **Google and SkyWater** introduced a **130nm open-source PDK**, enabling designers to work with **fully open-source** semiconductor fabrication tools.  

There is a **widespread misconception** that **130nm technology** is outdated, especially with modern chips reaching the **angstrom** scale. However, this belief is **incorrect** due to two key reasons:  

1️⃣ **Many applications do not require ultra-advanced nodes**, and **130nm provides sufficient performance** for those use cases.  
2️⃣ **Fabrication at 130nm is significantly more cost-effective** compared to smaller nodes, making it ideal for cost-sensitive designs.  

Moreover, **130nm chips are not slow**, as demonstrated by implementations from **Intel and OSU**, proving their capability in various applications.  

---

## **RTL to GDSII Flow: A Simplified Overview**  

The **RTL-to-GDSII** flow (Register Transfer Level to Graphic Design System II) consists of multiple steps that transform a high-level **hardware description** into a **physical chip layout** ready for fabrication. The key stages are:  

### **1️⃣ Synthesis**  
- Transforms **Verilog** (or other HDLs) into a **gate-level netlist** using standard-cell libraries.  
- Standard cells follow a **regular layout** and include multiple models such as **Electrical, HDL, and Spice views**.  

### **2️⃣ Floor Planning**  
- Determines the **optimal placement** of components to enhance performance, area utilization, and connectivity.  
- The primary goals include:  
   **Minimizing wire lengths** for better performance.  
   **Reducing signal delays** for timing optimization.  
   **Optimizing power distribution** across the chip.  
   **Maximizing efficient chip area utilization**.  

### **3️⃣ Power Planning**  
- Ensures stable and **reliable power delivery** through a structured **Power Distribution Network (PDN)**.  
- **Objectives of power planning:**  
  🔹 **Minimize voltage drop & noise**.  
  🔹 **Reduce resistances & capacitances** in the PDN.  
  🔹 **Ensure uniform power delivery** across the design.  
- **Power is delivered through VDD pads**, which are distributed across the chip using **parallel rectangular strips** to lower resistance.  

### **4️⃣ Placement**  
- Determines **where each component is positioned** on the chip.  
- **Components include:**  
  - **Standard cells** (logic gates, flip-flops).  
  - **Macros** (larger pre-designed functional blocks).  
  - **I/O Pads** (interfacing elements).  
- **Two-step process:**  
  - **Global Placement**: Roughly positions components.  
  - **Detailed Placement**: Fine-tunes locations to align with design rules.  

### **5️⃣ Clock Tree Synthesis (CTS)**  
- Before routing begins, the **clock network is constructed** to ensure **synchronized timing** across all sequential elements.  
- The goal is to **distribute the clock signal efficiently** while minimizing **clock skew and delay**.  

### **6️⃣ Routing**  
- Establishes **interconnections** between components using **various metal layers**.  
- The **Sky130 PDK** supports **6 metal layers**, each with predefined **thickness, pitch, and material properties**.  

### **7️⃣ Sign-Off Stage**  
Before manufacturing, the design undergoes **final verification checks**:  
**Design Rule Check (DRC)**  
✔ Ensures compliance with **fabrication constraints** and eliminates potential layout defects.  

**Layout vs. Schematic (LVS)**  
✔ Compares the **physical layout** against the **original schematic** to detect discrepancies.  

**Static Timing Analysis (STA)**  
✔ Verifies that the design meets **setup & hold time constraints** and achieves the **desired clock frequency**.  

---

## **Introduction to OpenLANE & striVe SoCs**  

### **OpenLANE: Open-Source ASIC Flow**  
OpenLANE, developed by **efabless & Google**, is a **fully automated open-source digital ASIC design flow**. It integrates multiple tools, including:  
✔ **OpenROAD** (physical design automation).  
✔ **SPEF-Extractor** (parasitic extraction).  
✔ **KLayout** (visualization & debugging).  
✔ **Custom optimization scripts** for efficient exploration.  

**Goal:** Generate a **clean GDSII file** (i.e., **no LVS, DRC, or timing violations**) with **zero human intervention**.  

### **StriVe Chipset Family**  
**striVe** is a series of **open-source SoCs** developed by **efabless**, designed for experimentation, research, and commercial applications using **OpenLANE and Sky130 PDK**.  

---

### **Key Takeaways**  
 The **130nm process remains relevant**, offering **cost-effective fabrication** and **adequate performance** for many applications.  
 The **RTL-to-GDSII flow** consists of **synthesis, placement, routing, power planning, verification, and sign-off**.  
 **OpenLANE** simplifies **ASIC design automation**, ensuring a clean and optimized **GDSII output**.  
 **StriVe SoCs** demonstrate the viability of **open-source chip design**.  









