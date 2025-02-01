# Timing Modeling Using Delay Tables  

#### Steps to Convert Grid Data into Track Data  

Within the `vsdstdcelldesign` directory, the `sky130_inv.mag` file holds key details such as power and ground (PG) connections, logic definitions, and port specifications. However, since OpenLANE functions as a Place and Route (PnR) tool, it does not require all of the data contained in the `.mag` file. The essential information needed includes boundary definitions, power and ground rails, as well as input and output connections. This is why `.lef` files are used. Our next step is to extract the LEF file from the MAGIC file and integrate it into the `picorv32a` design.  

When creating a standard cell, the following principles must be adhered to:  

- Input and output ports should be positioned precisely at the intersections of vertical and horizontal tracks to ensure proper routing access.  
- The width and height of the standard cell must be odd multiples of the horizontal and vertical track pitches, respectively.  
- Routing is performed on horizontal and vertical metal layers, known as tracks. The intersection of these layers forms a routing grid, also referred to as a routing matrix.  

Track details are stored in the `tracks.info` file, which can be found in the following directory:  
`~/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/openlane/sky130_fd_sc_hd/tracks.info`.  

Before and after modifying grid values, these track details play a crucial role in defining the routing structure.

![image](https://github.com/user-attachments/assets/1a24b2de-d364-4c72-983f-818db9eb0bea)

### Converting Magic Layout to Standard Cell LEF  

The **Library Exchange Format (LEF)** file contains crucial details about the standard cell library utilized in the design. It provides comprehensive information regarding the geometric structures, dimensions, metal layers, and other physical attributes of individual cells or macros within the library.  

To generate a LEF file from the `.mag` file, first, save the `.mag` file with a different name. This can be done by executing the **lef write** command in the **tkcon** terminal. Running this command will create a new LEF file with the specified filename.

![image](https://github.com/user-attachments/assets/92196ca3-a22d-4b7a-926d-73a71dd7b037)

### Introduction to Timing Libraries and Adding a New Cell in Synthesis  

Within the **pdks/sky130A/libs.ref/sky130_fd_sc_hd/lib/** directory, the **SKY130 PDK** contains **liberty timing files**, which store essential timing and power parameters for every cell required during **Static Timing Analysis (STA)**. These libraries are categorized into different **PVT (Process, Voltage, Temperature) corners**, such as **slow, typical, and fast**, with varying supply voltages (1.80V, 1.65V, and 1.95V). For instance, the file **sky130_fd_sc_hd__ss_025C_1v80** defines the **slow-slow (SS) corner**, meaning it operates at **maximum delay**, at **25°C temperature** with a **1.8V power supply**.  

To characterize each standard cell, **timing and power parameters** are derived by simulating it under **multiple operating conditions**, and this data is stored within the **liberty file**. During the **synthesis stage**, the **ABC mapping process** utilizes this file to match generic cells to actual standard cells.  

#### Steps to Integrate the New Cell  

1. Copy the extracted **LEF file** (`sky130_vsdinv.lef`) and the required **liberty files** (`sky130.lib*`) from **/openlane/vsdstdcelldesign/libs/** into the **src** directory of the **picorv32a** design.  
2. Modify the **config.tcl** file inside the **picorv32a** directory by adding the necessary configurations. This step ensures that:  
   - The **LIB_SYNTH** variable is set to define the liberty file for **ABC mapping** during synthesis.  
   - The **_FASTEST, _SLOWEST, and _TYPICAL** liberty files are assigned for **STA analysis**.  
   - The **EXTRA_LEFS** variable is updated to include the **custom inverter cell** in the flow.  
3. Launch the **Docker environment**, set up the **picorv32a** design, and integrate the new **LEF file** into the **OpenLANE** workflow using the specified commands.

[Screenshots of running the commands]

![image](https://github.com/user-attachments/assets/5c381346-69d9-4802-9f2c-e64b9199d86c)

![image](https://github.com/user-attachments/assets/22d1af43-85d9-4296-9467-32797639689c)

![image](https://github.com/user-attachments/assets/37af607e-b605-43cd-a7fe-f684c275c504)


***

### Understanding Clock Gating and Clock Tree Timing  

The **image above illustrates the impact of the enable pin** on **clock propagation**. In the case of an **AND gate**, the clock signal (**CLK**) is transmitted to output **Y** **only when the enable pin is set to 1**. Conversely, in an **OR gate**, the clock signal propagates to **Y** **only when the enable pin is 0**. If the enable pin is **1 in an OR gate**, the clock does not propagate, preventing **short-circuit power consumption**. This technique, which reduces **switching power consumption** in **clock tree design**, is known as **Clock Gating**.  

However, a key question arises—**how can this method be applied?** To understand this, consider the following **clock tree structure**.  

Examining the structure, we observe that **buffers at different levels** have **varying capacitive loads and buffer sizes**. However, as long as **buffers on the same level** share **identical sizes and loads**, the **total delay in each clock path remains constant**, ensuring that the **clock skew remains zero**. In reality, input transitions and output capacitive loads may vary across different levels, leading to **delay differences**.  

To analyze the timing characteristics of each cell, **delay tables** within the **.lef files** are referenced. Among various factors affecting delay, **output slew** is the most significant, as it depends on **load capacitance** and **input slew**. The input slew itself is influenced by the **previous stage buffer’s output capacitance and transition delay table**.  

Observing **level 2**, we notice that both buffers have **identical delay values** because their transition times, load capacitances, and buffer sizes are the same. Consequently, the **clock skew remains zero**. However, when these parameters differ, the **skew becomes negative**, potentially leading to **timing violations**. While small variations may not be critical in minor designs, they become **significant in large-scale circuits** with **millions of cells**. If the proper **clock tree synthesis (CTS) guidelines** are not followed, **timing issues** may arise.  

**Clock Tree Synthesis (CTS)** is the **process of designing a clock distribution network** that aims to **minimize skew** and **ensure synchronous circuit operation**.  

- **Skew** refers to the **difference in clock arrival times** at different points in the circuit.  
- **Slew rate** represents the **rate of change of the clock signal's voltage over time**.  
- **Latency** is the **overall delay experienced by the clock signal** as it propagates through the circuit.


***

### **Configuring Synthesis Settings to Optimize Slack and Integrate VSDINV**  

From the previous analysis, the current synthesis results indicate the following:  
- **Total negative slack (TNS) = -711.59**  
- **Worst negative slack (WNS) = -23.89**  
- **Chip area for module picorv32a = 147712.9184**  

To enhance timing performance, the next step involves making the synthesis more **timing-driven** using the following adjustments:  

1. **Analyze and modify synthesis strategy along with timing-related variables:**  
   - Setting **SYNTH_STRATEGY to delay 0** ensures the tool prioritizes delay optimization.  
   - The **index can be set to 0, 1, 2, or 3**, where **3 offers the best timing optimization** at the expense of increased area.  
   - Enabling **SYNTH_BUFFERING (set to 1)** ensures buffers are added to high-fanout cells to reduce **wire delay**.  
   - Activating **SYNTH_SIZING (set to 1)** allows automatic **cell resizing** (upsizing or downsizing) based on timing requirements.  
   - The **SYNTH_DRIVING_CELL** parameter specifies the **driving cell for input ports**, ensuring sufficient **drive strength for high fan-out** scenarios.  

Once these modifications are made, **synthesis is rerun**, leading to the following results:  
- **TNS = 0**  
- **WNS = 0**  
- **Chip area for module picorv32a = 209181.872**  

At this stage, the floorplan and placement steps can be executed.  

### **Floorplan and Placement Execution**  
If any **macro placement errors** arise, a temporary solution is to comment out **basic_macro_placement** in the **OpenLane/scripts/tcl_commands/floorplan.tcl** file. Since no macro is being introduced, this step is acceptable.  

Next, the following **commands can be executed sequentially** to proceed with placement:  

```bash
init_floorplan
place_io
global_placement_or
detailed_placement
tap_decap_or
detailed_placement
```

Once placement is complete, a **DEF file** is generated at:  
**runs/[date]/results/placement/picorv32a.placement.def**  

### **Verifying the Placement of sky130_vsdinv Cell**  
To confirm that the **custom inverter cell (sky130_vsdinv)** has been placed correctly, search for its instance in the **DEF file** using:  

```bash
cat picorv32a.placement.def | grep sky130_vsdinv
```

A list of instances will be displayed. Select any one instance (e.g., **41096**) and run the following command in **tkcon**:  

```sh
select cell 41096
```

Press **Ctrl+Z** to zoom into the selected cell. The placement should now be visible, showing that the **custom inverter cell (sky130_myinverter)** has been successfully integrated.  

To further inspect the placement, use the **expand command in tkcon**. This will display the cell’s **footprint**, illustrating how the **power and ground rails of sky130_vsdinv align with the power and ground rails of adjacent cells**.

[Screenshots of lab]

![image](https://github.com/user-attachments/assets/bc440de4-9a10-4285-b830-b4d1b309c955)
[Changing the values of Variables]

![image](https://github.com/user-attachments/assets/5fbf08ac-fbc0-490a-a6f0-6d789b510a56)
[Running the synthesis]

![image](https://github.com/user-attachments/assets/d5c5ba5d-2904-4277-b4f0-04adf97d67bf)



***

### **Timing Analysis with Real Clocks Using Open STA**  

#### **Setup Timing Analysis with Real Clocks**  
Once the **clock tree is constructed**, the **timing analysis** is performed on real clock signals.  

- **delta1** represents the **clock network delay at the launch flop**.  
- **delta2** corresponds to the **clock delay at the capture flop**.  

For a design to function correctly at a given frequency, it must satisfy the **slack equation**:  

\[
\text{Slack} = \text{Data required time} - \text{Data arrival time}
\]

If this condition holds, the slack is either **zero or positive**. However, when violated, slack turns **negative**, which is undesirable.  

---

#### **Hold Timing Analysis with Real Clocks**  
**Hold time** refers to the **duration for which a flip-flop (MUX2 model) must retain data before it can be transferred forward**. This is crucial to ensure stable data propagation.  

Unlike **setup analysis**, which involves **two different rising clock edges**, **hold analysis** is conducted using the **same rising clock edge** for both the **launch and capture flops**.  

A **hold violation** occurs when data propagation is **too fast**, primarily influenced by factors such as:  
- **Combinational delay**  
- **Clock buffer delays**  
- **Hold time requirements**  

In **hold analysis**, parameters like **clock period and setup uncertainty** are **irrelevant**, as both the **launch and capture flops receive the same clock edge**.


***

### **Lab Steps for Timing Analysis with Real Clocks Using OpenSTA**  

The objective is to analyze the **clock tree** as described earlier. The following steps outline how to perform **timing analysis using real clocks**:  

1. **Launch OpenROAD** by executing the `openroad` command.  
   - **Note**: In OpenROAD, timing analysis follows a different approach. A **database (db) file** is first created using **LEF** and **DEF** files, which is later utilized for analysis.  

2. **Generate the database (db) file** by running:  
   ```bash
   read_lef [path to merged.lef]
   ```  

3. **Load the DEF file from the CTS (Clock Tree Synthesis) stage**.  

4. **Create the db file** by executing:  
   ```bash
   write_db pico_cts.db
   ```  

5. **Read the required files**:  
   - **Load the db file**  
   - **Import the Verilog files**  
   - **Read the Liberty timing library**  
   - **Load the SDC constraints**  

6. **Set the propagated clock** to compute the actual **clock path delay** by using the command:  
   ```bash
   set_propagated_clock [all_clocks]
   ```  

7. **Finally, analyze the timing results**.


***

Here’s a rephrased version of your content with varied sentence structure while preserving the original meaning:  

---

### **Lab Steps to Execute OpenSTA with Correct Timing Libraries and CTS Assignment**  

TritonCTS is designed to optimize based on a single corner, whereas the previously included libraries used for timing analysis consider both minimum and maximum corners. This approach is not entirely accurate, so it is necessary to exit OpenROAD and re-enter, ensuring that timing analysis is conducted only for the typical corner.  

**Note:** During CTS construction, buffers are inserted to meet skew requirements. These buffers are selected from the **CTS_CLK_BUFFER_LIST**, which can be adjusted as needed.  

When TritonCTS generates the clock tree, it attempts to use each buffer specified in **$::env(CTS_CLK_BUFFER_LIST)** in ascending order, from the smallest to the largest, until the desired skew is achieved. The default list includes:  
`sky130_fd_sc_hd__clkbuf_1 sky130_fd_sc_hd__clkbuf_2 sky130_fd_sc_hd__clkbuf_4 sky130_fd_sc_hd__clkbuf_8`  

The **target skew** is stored in **$::env(CTS_TARGET_SKEW)**.  

From the STA results, it is evident that `sky130_fd_sc_hd__clkbuf_1` is the most frequently used buffer. However, modifying **$::env(CTS_CLK_BUFFER_LIST)** allows us to experiment with different buffers and observe their impact on STA and chip area.  

To modify **$::env(CTS_CLK_BUFFER_LIST)**, the **tcl lreplace** command can be used.  

By default, CTS uses the **CURRENT_DEF** environment variable, which refers to the DEF file from the last CTS run. However, since CTS should be executed using the placement DEF file, we must update **$::env(CURRENT_DEF)** to point to the placement DEF before running **run_cts**.  

After implementing these changes, analyze the post-CTS STA results compared to the previous run. In this case, only `buf_2` was used instead of `buf_1`, leading to an improvement in the Worst Negative Slack (WNS) since larger clock buffers were applied.  
