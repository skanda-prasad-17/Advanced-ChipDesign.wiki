# **Labs - Openlane**
### Task:
* Run "picorv32a" and generate the synthesis
* Calculate the flop ratio

$Flop Ratio  = Number of D Flip Flops / Total Number of Cells$
 
$Percentage = Flop Ratio * 100$

Commands to do the following:

`# Change directory to openlane flow directory`
`cd Desktop/work/tools/openlane_working_dir/openlane`

`# alias docker='docker run -it -v $(pwd):/openLANE_flow -v $PDK_ROOT:$PDK_ROOT -e PDK_ROOT=$PDK_ROOT -u $(id -u $USER):$(id -g $USER) efabless/openlane:v0.21'`
`# Since we have aliased the long command to 'docker' we can invoke the OpenLANE flow docker sub-system by just running this command`
`docker`