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

