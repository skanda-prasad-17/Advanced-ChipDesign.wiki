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


### **Introduction to CMOS Layout and Fabrication Process**  

The 16-mask CMOS fabrication process involves multiple steps, starting with the creation of active regions and progressing through well formation.  

#### **Step 1: Selecting the Substrate**  
The fabrication begins by choosing a suitable substrate, which serves as the foundation for the entire design. The most commonly used substrate is P-doped silicon, which is typically less doped than the wells that will be formed later.  

#### **Step 2: Defining Active Regions**  
To establish the transistor regions, isolation between different pockets must be ensured. This is achieved through the following process:  

1. Grow a **40nm Silicon Dioxide** layer.  
2. Deposit an **80nm Silicon Nitride** layer.  
3. Apply a **photoresist layer** on top.  
4. Place **Mask-1** over the photoresist, ensuring it covers areas that should remain intact, thereby protecting the active transistor regions.  
5. Expose the structure to **UV light**, which removes unprotected photoresist.  
6. Strip away the **mask-1 and photoresist layers** from the surface.  
7. Heat the chip in a furnace to facilitate oxide growth in the exposed regions.  
8. Remove the **Silicon Nitride (Si₃N₄) layer** using hot phosphoric acid, leaving behind only the P-substrate and SiO₂.  

#### **Step 3: Forming N-Well and P-Well Regions**  
The next stage involves creating N-well and P-well regions for PMOS and NMOS transistors, respectively:  

1. Deposit a fresh **photoresist layer** to define the well regions.  
2. Apply **Mask-2** to shield the N-well (PMOS region) while the P-well (NMOS region) is formed.  
3. Similarly, use **Mask-3** to protect the P-well while creating the N-well.  
4. Expose the wafer to **UV light**, which removes photoresist from the unprotected areas.  
5. Place the chip in a furnace, allowing **boron (B)** to diffuse into the P-well and **phosphorus (P)** to diffuse into the N-well. This step, known as the **Twintub process**, ensures proper well formation.  

This sequence of steps lays the foundation for CMOS fabrication, ensuring precise transistor isolation and well formation necessary for circuit operation.