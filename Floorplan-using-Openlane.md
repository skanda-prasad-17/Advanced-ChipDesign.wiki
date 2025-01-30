If we go to the following directory, we can see the variables required in running the floorplan in Openlane:

`cd Desktop/work/tools/openlane_working_dir/openlane/configuration`

After changing the directory, we can look at the variables by running `ls -ltr` command:

![image](https://github.com/user-attachments/assets/6c0adc08-b670-482f-a807-225eec716f53)

We can see various parameters such as Utilization, Aspect Ratio etc. There is no compulsion to set the values of all the variables. We can set values for any required variable along the flow.

Let us run the floorplan with the default settings in Openlane using the command `run_floorplan`:

