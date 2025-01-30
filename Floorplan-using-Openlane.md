# **Running Floorplan in Openlane**
As we saw in the previous section of floorplan theory, there are certain elements such as the dimensions of core, die etc. to be set in the Openlane tool. 

To see all the variables, change the directory to "configuration" by the code - `cd Desktop/work/tools/openlane_working_dir/openlane/configuration`
Then, open all the files using the command `ls -ltr`. Then, open the `README.md` file by the command `less README.md`. Here, you will be able to see all the variables:

![image](https://github.com/user-attachments/assets/93602bf2-7da3-4e00-9e7c-e69853c622d7)

It is not necessary to specify each variable. It can be set along with the process as the entire system is process driven.

![image](https://github.com/user-attachments/assets/e36acc05-edbc-4e01-bf99-59fe47be6127)

Here, we can see the default parameters for various switches such as Metal, IO configuration etc.
There are priorities for the values to be set in the variables:
1. First will be sky130 file
2. The next priority will be given to config.tcl
3. The last priority will be given to README.md file

Now, let us run the floor plan using `run_floorplan` command:

![image](https://github.com/user-attachments/assets/c6aebeea-67cc-4296-84f9-751f5d1bac59)

In Openlane, it is important to note that the vertical and horizontal metals are set one more than what we specify. For example, if the vertical metal is specified as 3, then it will be 4.

 
![image](https://github.com/user-attachments/assets/90954a99-30b1-44c9-96c4-eb48e7b7effa)

In the image above, the DIEAREA consists of the area of the Die in the chip. The values given are in database units. _1 Micron = 1000 database units._

$Database$ $Units$ $/$ $1000 =$ $Dimensions$ $of$ $the$ $chip$

In this case:

$660685 / 1000 = 660.685$

$671405 / 1000 = 671.405$

## **Reviewing floorplan using Magic Tool*
After the command is written to open the floorplan in the Magic Tool, we can see the following screen: 

![image](https://github.com/user-attachments/assets/30e5eef1-c31f-4ee1-b8c4-da0c66277348)

![image](https://github.com/user-attachments/assets/a355ee70-5379-4d4f-a1d9-aba19fb46a4c)

![image](https://github.com/user-attachments/assets/e4a708bc-04ac-416f-a983-b0c00c4e152f)













