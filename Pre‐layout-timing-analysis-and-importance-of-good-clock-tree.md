### Timing Modeling Using Delay Tables  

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



