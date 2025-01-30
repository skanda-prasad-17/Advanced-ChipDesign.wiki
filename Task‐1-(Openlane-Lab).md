# **Task 1**
* Run "picorv32a" and generate the synthesis
* Calculate the flop ratio

$Flop$ $Ratio  =$ $Number$ $of$ $Flip$ $Flops$ $/$ $Total$ $Number$ $of$ $Cells$
 
$Percentage =$ $Flop$ $Ratio * 100$

Commands to do the following:
1. _Run the picorv32a and do the synthesis_
```bash
# Change directory (cd) to openlane directory
cd Desktop/work/tools/openlane_working_dir/openlane

# Docker will be used to create a container which contains all the necessary packages and dependencies that the OpenLane tools need
docker
```

On running the command, we can see this result:
![image](https://github.com/user-attachments/assets/8d71994a-b88c-42b0-a165-d66c103da738)

```bash
# After entering the open lane directory and running the docker command, the next step is to run it in interactive mode using the following command
./flow.tcl -interactive

# After the interactive mode is activated, we need to select the packages required for proper functionality. This can be done using the following code
package require openlane 0.9

# Now, to run any design - we must prepare by creating and merging specific files and directories for running any design. In our case, it is the picorv32a
prep -design picorv32a

# Next step is to run the synthesis 
run_synthesis
```
On running all these commands, we can see the following result:
![image](https://github.com/user-attachments/assets/10e3d800-2cb0-4074-bfc1-3743029585af)

The number of flip flops and total number of cells are found in this output of synthesis:
![image](https://github.com/user-attachments/assets/f722a8a4-a33a-4412-a652-3be04cfbd2d0)

From the image above, the values are:

$Flip$ $Flops =$ $1613$

$Total$ $Number$ $of$ $Cells =$ $18036$

$1613/18036 = 0.0894322466178754$

$Percentage = 0.0894322466178754*100$

$= 8.943224661787536 $%



