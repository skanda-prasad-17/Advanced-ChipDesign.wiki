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

### CMOS Inverter Simulation Using SPICE  

The simulation process begins with the `.op` analysis, where the input voltage \( V_{in} \) is varied incrementally from 0V to 2.5V in steps of 0.05V. The technology-specific parameters for the 0.25µm NMOS and PMOS transistors are defined in the `tsmc_025um_model.mod` file.

![image](https://github.com/user-attachments/assets/8dbde76a-9113-4780-8cfa-e4258301a315)
  

To carry out the simulation, follow these steps:  

1. **Launch the NGSPICE simulator.**  
2. **Load the circuit description** using the `source` command.  
3. **Run the simulation** by executing the `run` command.  
4. **Set the plotting environment** with `setplot`, which allows selecting different simulation outputs based on the available data.  
5. **List available nodes** by using the `display` command.  
6. **Plot the desired waveforms** by entering `plot out vs in`, which will generate a graphical representation of the output versus the input.

![image](https://github.com/user-attachments/assets/3a848f90-30a3-48fe-a33b-374f2e38548d)

### Switching Threshhold VM

Let us compare the grapgh of two instances where:
* SPICE waveform for the first instance: Wn = Wp = $0.375$ u and $Wn/Ln=Wp/Lp=1.5$
* SPICE waveform for the second instance: Wn = $0.375$ u; Wp = $0.9375$ u and $Wn/Ln= 1.5$ & $Wp/Lp=3.75$

![image](https://github.com/user-attachments/assets/fcc7b581-d86f-4f70-a4b1-2fd05812c3b1)

**Key Observations:**  

- The resulting graphs exhibit similar patterns, reinforcing the reliability and consistency of CMOS technology.  
- The stability of a CMOS circuit is primarily influenced by two critical parameters: the switching threshold and propagation delay.  
- The switching threshold is the voltage level at which the input and output voltages are equal, with both PMOS and NMOS transistors operating in the saturation region. At this point, both transistors are simultaneously conducting, increasing the likelihood of leakage current as a direct path is formed between VDD and GND. This effect can lead to short-circuit conditions.

![image](https://github.com/user-attachments/assets/206f1aec-da92-4fc1-b7ee-8f50b293587f)

[IMAGE CREDITS - Github Repository by Ojaswi Shah]

A DC transfer analysis is used to determine \( V_m \). The voltage is swept from 0V to 2.5V in 0.05V increments during the simulation.

![image](https://github.com/user-attachments/assets/f1761760-def4-4a77-b1c7-bff89d942e14)

![image](https://github.com/user-attachments/assets/30b17c09-d64d-4928-9e60-f8c9f71f16d6)

### Stpes to clone Github Repository
* Here, we will be importing the files from a github repository i.e. cloning to our Linux machine. We have to run the following command to import - `git clone LINK OF THE GITHUB REPOSITORY`. 
[NOTE - This is being done to get the custom inverter layout]
* After importing, we will be transferring the Sky130A tech file to the folder of the github repository which we have imported using the command `cp` followed by the path of the location.
* Then, we can open the custom inverter layout using Magic tool.

[Result after cloning the Github Repository]

![image](https://github.com/user-attachments/assets/b46af13c-2162-4eea-906c-2177f1fad2a3)

This is how the custom inverter layout will look in the Magic tool:

![image](https://github.com/user-attachments/assets/f4df995d-9f24-451f-ad60-ebc5780d2cfd)


***

### **CMOS Layout and Fabrication Process**  

The **CMOS fabrication process** follows a **16-mask** methodology. The steps involved are detailed below:  

### **Step 1: Defining Active Regions**  
Fabrication begins with the selection of a **substrate**, which serves as the foundation for the entire circuit. **P-type silicon** is the most commonly used substrate, typically having a lower doping concentration compared to the wells.  

To create **isolated active regions** for transistors, the following steps are carried out:  
- **Silicon dioxide (SiO₂)** is grown to a thickness of **40 nm**.  
- **Silicon nitride (Si₃N₄)** is deposited, forming an **80 nm protective layer**.  
- A **photoresist layer** is applied across the surface.  
- **Mask-1** is added on top of the photoresist to shield the areas meant to remain intact.  
- **UV light exposure** selectively removes unprotected regions.  
- The **photoresist and mask layers** are stripped away.  
- The wafer is **placed in a furnace** to facilitate further **oxide growth** in exposed areas.  
- The **Si₃N₄ layer is etched away** using hot **phosphoric acid**, leaving only the **P-substrate and SiO₂** layers intact.  

### **Step 2: Formation of N-Well and P-Well**  
To define the **N-well (for PMOS) and P-well (for NMOS)**, the following steps take place:  
- A **photoresist layer** is applied, marking areas to be protected.  
- **Mask-2** is used to protect the **N-well**, allowing the **P-well** to be created.  
- **Mask-3** is used to shield the **P-well** while forming the **N-well**.  
- The exposed areas undergo **UV light exposure** to remove unwanted layers.  
- The wafer is then placed in a **furnace**, where **boron (B) diffusion** forms the **P-well**, and **phosphorus (P) diffusion** forms the **N-well**. This process is known as the **Twin-Tub Process**.  

### **Step 3: Gate Formation**  
- A **photoresist layer** is applied, and **Mask-4** is deposited to define gate regions.  
- **UV light is used to remove** the unprotected photoresist.  
- To **control the threshold voltage**, low-energy **boron is implanted** into the **P-well** using **Mask-4**, and **phosphorus/arsenic is implanted** into the **N-well** using **Mask-5**.  
- The **oxide layer, which may be damaged during implantation, is repaired** by first removing any excess SiO₂ using **hydrofluoric acid** and then regrowing a high-quality **oxide layer** over the P-substrate.  
- A **polysilicon film** is deposited, followed by the application of **Mask-6**. Using **photolithographic etching**, the **polysilicon is patterned** to form the **gate electrode**.  
- Finally, the **mask is removed**, completing the **gate terminal formation**.  

### **Step 4: Lightly Doped Drain (LDD) Formation**  
To counteract **hot electron effects** and **short-channel effects**, lightly doped drain structures (LDD) are introduced:  
- **Mask-7** defines **lightly doped N-type regions** in NMOS transistors.  
- **Mask-8** defines **lightly doped P-type regions** in PMOS transistors.  
- **Heavily doped impurities (N+ for NMOS and P+ for PMOS) are introduced** to define the actual source and drain terminals.  
- The lightly doped regions serve as buffers, ensuring **proper spacing** between the source and drain, preventing **hot carrier injection** and mitigating **short-channel effects**.  
- **Silicon dioxide (SiO₂) is deposited** to shield these lightly doped regions, and **spacers are created** using **plasma anisotropic etching**.  

### **Step 5: Source and Drain Formation**  
To avoid **channeling effects**, where ions penetrate too deeply into the substrate:  
- A **thin screen oxide** is introduced to **control implantation depth**.  
- **Mask-9** facilitates **N+ implantation** for NMOS transistors.  
- **Mask-10** enables **P+ implantation** for PMOS transistors.  
- The **sidewall spacers help retain N-/P- characteristics** while implanting the heavily doped N+/P+ regions.  
- A **high-temperature annealing process** is carried out to activate the dopants and ensure proper junction formation.  

### **Step 6: Local Interconnect Formation**  
Local interconnects are essential as they **define electrical characteristics** and form the **only accessible connections** for the user. The following steps are performed:  
- The **thin screen oxide is removed**, exposing the **source, drain, and gate terminals** for contact formation.  
- **Titanium (Ti) is deposited** due to its **low resistivity**, ensuring efficient electrical conductivity.  
- **Titanium disilicide (Ti₂Si₂)** is used to establish local interconnections.  
- **Mask-11** is employed to refine these connections, and **Titanium Nitride (TiN) is selectively etched** via **RCA cleaning**, defining the first-level contacts.  

### **Step 7: Higher-Level Metalization**  
This stage involves forming metal layers for interconnects:  
- The surface of the wafer, which has become uneven due to the previous steps, is **coated with a layer of Silicon Dioxide (SiO₂)**, which is doped with either **phosphorus (Phosphosilicate Glass - PSG)** or **boron (Borophosphosilicate Glass - BPSG)**. **Boron reduces the temperature** required for the process.  
- To ensure a smooth surface, **Chemical Mechanical Polishing (CMP)** is employed to **planarize the wafer**.  
- Contact holes are created using **photolithography**, after which:  
  - **Mask-12** is applied for defining the **first-level contact holes**.  
  - **Mask-13** is used for **depositing the first aluminum contact layer**, which connects to the contact holes.  
  - **Mask-14** defines the **second-level contact holes**.  
  - **Mask-15** is used for the **second aluminum contact layer**, establishing interconnects between different layers.  
  - **Mask-16** is applied to finalize connections with the **topmost metal layer**, completing the **fabrication process**.  
