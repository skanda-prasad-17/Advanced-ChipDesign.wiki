# **Introduction to Basic Functions and extracting Spice Netlist**

This is the layout which we had opened in the Magic tool by cloning the Github Repository. The following image explains the parts of the layout:

![image](https://github.com/user-attachments/assets/0b3c21c3-ea8c-43b7-869b-5028c93b4589)

[IMAGE CREDITS - Github Repository by Ojaswi Shah]

### Lab Steps to Create STD Cell Layout and Extract SPICE Netlist
We need to extract SPICE custom inverter layout. We need o run the following commands in tkcon:

```bash
extract all
ext2spice cthresh 0 rthresh 0 --> This extracts the parasitic information
ext2spice
```
After running, the reult will look like this:

![image](https://github.com/user-attachments/assets/e4a995ff-3ddc-4a63-a09e-d32fcb66721b)


***


The previous section presents the default SPICE deck file utilizing Sky130. To generate a transient response plot, we can now make modifications to this file. The final SPICE deck file is created by implementing the following edits using the code `vim _filename_`

![Screenshot from 2025-02-01 15-35-37](https://github.com/user-attachments/assets/4ef2c429-db7d-4f8b-9269-4d669c2195a7)

The changes can be made by pressing "i" key to enter into insert mode. After the changes, `:wq!` should be typed to save and exit.
Then, we can run the NGSPICE using the command `ngspice _filename_` which will give the following oitput:

![Screenshot from 2025-02-01 15-36-04](https://github.com/user-attachments/assets/0532db01-463a-4411-bc22-e2a148fa73ee)

Then, we should type the comman `plot y vs time a` to plot the graph. The output will be the following screen:

![image](https://github.com/user-attachments/assets/77586a45-ce62-41b2-8199-42932235af46)

Let us change C3 to 2 and plot the grapgh again:

![image](https://github.com/user-attachments/assets/dd1497e8-f5ed-4e70-a172-713039d5c1ef)




