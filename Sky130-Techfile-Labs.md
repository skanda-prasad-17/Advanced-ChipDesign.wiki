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

