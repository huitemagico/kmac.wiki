# KMAC-technical description
Rev December 13, 2023
About this page: has the description of the main modules of KMAC

## The flow diagram of KMAC
                                           
![kmac Data Flow Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacflowdiagram01.png)

This [data flow](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-old-data-flow-diagram) shows the main blocks of the lib.rs (main program)

## The KMAC architecture diagram

![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)

## Modules
After you have download the kmac from github, you has the lib.rs, test.rs, kmacusermod.rs

The kmacusermod.rs is the main part that the user can modify for obtain another system.

## Some Functions Explained

### savemsg
This 'savemsg' function manages a set of 'receivers' that are filled according to the nummsj.<br>
In other words, it is a handmade and rustic implementation of something similar to storing in an array,
which I haven't been able to program. :-/ <br>
The receivers are placed as is on the dashboard line.
Objective: a handmade implementation of a log or trace.
There are 7 receivers, arbitrarily.
The caller is responsible for incrementing the index.