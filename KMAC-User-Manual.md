# KMAC User Manual
 Rev December 26, 2023 Deliverable 2&3

## About
 This page contains the documentation for the shells command for run and test the program "vending machine example".
Additionally, it describes the context of KMAC, outlining where the "Vending Machine" example fits in.


## Context: What is KMAC: The three views of KMAC.- 

The three views of KMAC are: The KMAC template, the KMAC Vending Machine model application example, and the extensions.

For a correct understanding of **'how to use'** KMAC, it is necessary to highlight that there are three views or contexts of the KMAC program.

### (a) The KMAC program, that provides **an template**. 
The context is the contract built with the SOROBAN library, and the intention to approach this context is a technical motivation. 
The programming of KMAC aims to be programming with design patterns, in such a way as to learn these design patterns with the SOROBAN Rust SDK library. Please see the chapter ['Design Patterns Used in KMAC.'](https://github.com/huitemagico/kmac/wiki/Design-Patterns) 
For the overview of KMAC program, please see the chapter [KMAC-technical description](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description).

### (b) The example of the Vending Machine. 
This is the Proof of Concept (POC) of the KMAC template's feature, to be able to build a  system with the model of a Finite State Machine. 
In this view, the interest lies in **how the Vending Machine model works** through the commands given to the contract and how the contract responds to these commands. 
To understand the 'sequence' of the Vending Machine system, one must first visualize the model with the diagram, (see diagram) and then input the commands and obtain the expected response.

### (c) How to extend the template.
The extensions, or how to leverage the template by 'extending' its functionality. 
This is the 
. In this view, it is necessary to understand **how to create 'new user functions'** in such a way that the 'core' of KMAC remains untouched. This way, we are leveraging the already tested code of the core, focusing on the 'business itself' of a new system. 
 Please see the details at chapter [KMAC-extending user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions).
To achieve this, KMAC provides [functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#some-functions-explained) (from 7 to 15) that can be filled by the user constructor to build a new system. This is how the example of the Vending Machine has been constructed. From an architectural point of view, there are issues to address, such as defining the context passed to each function. This context includes the current state, the proposed state, and the user working on that transaction.

**With this in consideration, the rest of the page talks about "The vending machine example"**.<br>

Note: Please read the description of the flow and transactions at [kmac2 Documentation](https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation)

# The "vending machine" as an KMAC model application example.
##  Description of (1) what the diagram is, (2) what the application or example is, and (3) what the states and transitions are.
(1) What the diagram is : The diagram below is an [finite state machine diagram](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-finite-state-machine-model)<br>
(2) What application example: with the intention of modeling a [vending machine example](https://github.com/huitemagico/kmac/wiki/Vending-Machine-Hardware)<br>
(3) What the states and transitions are: Referring to the diagram below, the "states" are the steps through which the system (in this case, the vending machine) flows. The "transitions" are external (e.g., pressing a button) or internal (activation of a sensor) events that trigger the transition to a state. The correct system flow is modeled by the FSM, and the KMAC program ensures that this flow is correct, meaning that no transaction is processed unless permitted according to the current state of the system.<br>

## About the number of the cells, number of functions and coordinates
In the diagram below, you could see numbers like this : '1-f1' painted in RED (cell coordinate sequence-function number). And numbers like this (0,0) painted in BLUE (cell coordinate) .<br>
For the meaning of that, please refer to [KMAC how add user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)








![Vending Machine Example](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

## The vending machine example: The sequence of command shell transactions takeaways:
## Transactions explained


| Actor|stage| Transaction Name |Action|Initial State| Final State|
| --- | --- |--- |--- |--- |--- |
| Admin|kmac setup  |kmac setup| [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)|na| na |
| Admin|setup |cldrst | "Cold reset". Set the machine at A state|doesnt matter| A |
| Admin|setup |rstkadm | "Set key of admin" Set the admin address into the storage. Set the machine a "B" state|A|B|
| Admin|setup| svb1adr | "Set the buyer address" into the storage. Equivalent to "activation" the machine. Set the "C" state|B|C|
| Admin|int| retact | "Return to activ", Set C state again, after coffee delivery (internal trx*)|F|C|
| Admin|int| maint | "Maintenance" Set the machine at D state |F|D|
| Admin|int| outofs | "Out of service". Set the machine at A state |doesnt matter|A|
| Buyer|normal cycle |selcofb |Select coffee blend. The machine must be in state 'C'. The transaction is an [user function](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#user-function)- Therefore, the KMAC core [guarantees the flow defined of the FSM](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#how-the-kmac-logic-implement-an-finite-state-machine) (in this case, going to state E, from State C). Go to state E| |C|E|
| Buyer|normal cycle |buypay |Buyer pays  |E|F|

| selcofb.sh| Select coffee blend. The machine must be in state 'C'. The transaction is an [user function](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#user-function)- Therefore, the KMAC core [guarantees the flow defined of the FSM](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#how-the-kmac-logic-implement-an-finite-state-machine) (in this case, going to state E, from State C). Go to state E|
| Admin|normal cycle |See the values stored.Shell command.[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#read-the-values-stored-at-storage--explanation)|.  |na|na|



### The table of transactions and states










## The vending machine example: Version December 19, 2023 output example and explanation
This paragraph shows a run of the program, showing (a) the command (b) the output of the[dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results).
<pre>

 cld*
[["X","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 1","Admin Function OK","A","???",
"kmacversion","NoOldMessage0","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
$ rstkadm.sh
[["A","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 2","Admin Function OK","B","???",
"kmac version","cldrst","rstkadm","nummmsg",".",".",".",".",".","."],[2,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
$ svb1adr.sh
[["B","stored B1STAD didnt existed","input user =stored KSTADR","Fn 3","Admin Function OK","C","???",
"kmac version","rstkadm","svb1adr","nummmsg",".",".",".",".",".","."],[9,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
$ selcofb.sh
[["C","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 7","SELECTED COFFEE BLEND!",
"USER Function Proc OK","kmac version","svb1adr","selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
$ buypay.sh
[["E","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 8","BUYER PAYED","USER Function Proc OK",
"kmac version","selcofblnd","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
$ retact.sh
[["F","input user <>stored B1STAD","???","input user =stored KSTADR","Fn 9","RETURN TO ACTIVE STATE",
"ADMIN FLOW Function Proc OK","kmac version","buyerpay","retactiv","numm msg",".",".",".",".",".","."],[33,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]


$ cldrst.sh <---------COMMAND
[["X","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 1","Admin Function OK","A","???",
"kmac version","NoOldMessage0","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]


Breaking down:
"X" => state at the time of receiving the transaction
"stored B1STAD didnt exist" => at the time of executing the command, the buyer's key was not stored
"stored KSTADR didnt exist" => at the time of executing the command, the kreator's (admin) key was not stored
"Fn 1" => the function number (see functions and transactions)
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
"A" => state in which the contract remained after applying the transaction
"kmac version" => the program version
"NoOldMessage0" => there was no previous message (transaction) in the storage
"cldrst" => the name of the transaction, which was provided in the shell command
(the rest of the values are for developer analysis)


$ rstk*
[["A","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 2","Admin Function OK","B","???","kmac version","cldrst","rstkadm","numm msg",".",".",".",".",".","."],[2,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]


"A" => state at the time of receiving the transaction
"stored B1STAD didn't exist" => at the time of executing the command, the buyer's key was not stored
"stored KSTADR didn't exist" => at the time of executing the command, the kreator's (admin) key was not stored
"Fn 2" => the function number (see functions and transactions)
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
"B" => state in which the contract remained after applying the transaction
"kmac version" => the program version
"cldrst" => previous message (transaction) in the storage
"rstkadm" => the name of the transaction, which was provided in the shell command

$ svb1*
[["B","stored B1STAD didnt existed","input user =stored KSTADR","Fn 3","Admin Function OK","C","???","kmac version","rstkadm","svb1adr","numm msg",".",".",".",".",".","."],[9,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

"B" => state at the time of receiving the transaction
"stored B1STAD didn't exist" => at the time of executing the command, the buyer's key was not stored
"input user = stored KSTADR" => at the time of executing the command, it is verified that the "user" is the same data as the kreator's (admin) key stored in the storage
"Fn 3" => the function number (see functions and transactions)
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
"C" => state in which the contract remained after applying the transaction
"kmac version" => the program version
"rstkadm" => previous message (transaction) in the storage
"svb1adr" => the name of the transaction, which was provided in the shell command



$ selco*
[["C","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 7","SELECTED COFFEE BLEND!","USER Function Proc OK","kmac version","svb1adr","selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]




"C" => state at the time of receiving the transaction
"input user = stored B1STAD" => before executing the transaction, the "user" is always compared with the stored buyer's key
"input user <> stored KSTADR" => before executing the transaction, the "user" is always compared with the stored KREATOR key
"Fn 7" => the function number (see functions and transactions)
"SELECTED COFFEE BLEND!" => message returned by the "user" function.
"USER Function Proc OK" => condition returned by the "user" function.
"kmac version" => the program version
"svb1adr" => previous message (transaction) in the storage
"selcofblnd" => the name of the transaction, which was provided in the shell command


$ buy*
[["E","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 8","BUYER PAYED","USER Function Proc OK","kmac version","selcofblnd","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

"E" => state at the time of receiving the transaction
"input user = stored B1STAD" => before executing the transaction, the "user" is always compared with the stored buyer's key
"input user <> stored KSTADR" => before executing the transaction, the "user" is always compared with the stored KREATOR key
"Fn 8" => the function number (see functions and transactions)
"BUYER PAYED" => message returned by the "user" function.
"USER Function Proc OK" => condition returned by the "user" function.
"kmac version" => the program version
"selcofblnd" => previous message (transaction) in the storage
"buyerpay" => the name of the transaction, which was provided in the shell command


$ buy*
[["F","input user =stored B1STAD","input user <>stored KSTADR","Trx NOT in FLOW!","Fn 8","USER Function Error","F","kmac version","buyerpay","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]


Example of a trx that does not correspond to the flow defined by the FSM

"F" => state at the time of receiving the transaction
"input user = stored B1STAD" => before executing the trx, the "user" is always compared with the key of the buyer stored
"input user <> stored KSTADR" => before executing the trx, the "user" is always compared with the key of the KREATOR stored
"Trx NOT in FLOW!" => the core (lib.rs) internally, based on the defined function matrix, finds that the transaction does not correspond to the flow defined by the FSM
"Fn 8" => the function number (see functions and transactions)
"USER Function Error" => message delivered by the core
"F" => state at the end of the transaction process
"kmac version"
"buyerpay" => previous message (transaction) in storage
"buyerpay" => the name of the transaction, which was provided in the shell command

</pre>

## Vending Machine Example Sequence Diagram
This is another view of the transactions involved in the Vending Machine example.<br>
The diagram shows how the KMAC core ensures that the transactions of the buyer and admin are authorized only for these addresses.

![Vending Machine Example Sequence Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacsequencediagram.png)










## About this page
Rev. December 12, 2023
This is the documentation page for 'kmac Deliverable 2&3 Documentation.'

The Stage 2 build encompasses the entire process of one example of Finite State Machine (FSM), specifically a model for a 'Vending Coffee Machine.'<br>
The Stage 3, complete the documentation.
## The three views of KMAC and their docs
 The KMAC project has [Three views](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual).(three aproachs): <br>
 The KMAC Vending Machine model application example, the KMAC template,and the extensions.

| Approach or View|Description |Where|
| --- | --- |--- |
| KMAC template| (the program)|[KMAC Tech description](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description)|
| Vending Machine POC of the KMAC |description of the Vending machine  |(here. this page)|
| Extensions|How to build another example  |[New model how to](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)|

With this in consideration, the rest of this page explain  the "example of the Vending Machine".
 
## The "example of the Vending Machine" as the Proof of Concept (POC) of the KMAC

KMAC serves as a **model and template for building examples** of systems that can be constructed with a 'Finite State Machine' model.
So, it is useful to present KMAC with a system.

This system is the **'Vending Machine Model,'** which is explained in the following paragraphs.

## The complete Vending Machine Process (VMP) as POC of the KMAC

### The 'Business' View
#### Actors and transactions
 The actors of the Vending Machine Process are:  (a) The administrator (b) the buyer.

 The administrator (sometimes referred to as Kreator in KMAC) is responsible for setting up the machine. 
 The administrator can send his "own" transactions: (see table above).

#### Setup
 The setup of the Machine involves: 
 (a) complete cold reset the machine (coldreset)
 (b) store their own address (of the admin)
 (c) store the address of the buyer.(note: the kmac only works with "one" buyer).

#### Normal cycle
 When the administrator sets the buyer's address (see trx svb1adr.sh at the table above), the machine becomes ready to accept user input, and its state transitions to "State C" (active machine, ready). 
 (d) The buyer can then input the "select coffee blend," transitioning the machine to state E, "waiting for payment." 
 (e) When the buyer initiates the "buyer payment" transaction (trx buypay.sh), the machine moves to state "F" (delivering the coffee).

The "normal" next state (in an complete real model, this must be set by an internal actor. This feature is not implemented in KMAC) is to "return to the active state." To accomplish this, the external user (who is sending the transactions) must initiate the "return to active" transaction (using the command retact.sh), causing the machine to transition to state "C."

### The complete FSM Diagram of the Vending Machine
![VMP transactions](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

### The flow of transactions
To understand the transactions, refer to the diagram above.<br>
 "no state" : the contract has been built and deployed recently.<br>
 Administrator send cldrst trx. Machine go to A state.<br>
 "A state": accepts cldrst again or rstkadm trx. <br>
Admin send rstkadm trx set the "B state". <br>
 Admin send svb1ad trx, set the "C state". <br>
 Buyer send selcofb trx. <br>
The buyer sends the 'Blend selection,' instructing the machine to transition to state 'E,' 'Waiting Payment.' <br>
From the 'Waiting Payment' state, the machine can transition to two main states. <br>
 Buyer send buypay trx.<br>
 If the buyer pays, the machine moves to state 'F,' 'giving the coffee.' <br>
The normal transition from state 'F' is to return to state 'C.' <br>
The transaction for this involves a 'Supervisor Operation, Internal,' a transaction sent by the Creator (or Admin Supervisor) after the machine's sensor signals that the coffee has been served. <br> Note: KMAC doesn't support internal transactions, which is why we simulate it with the retactiv transactions sent by the shell.<br> 
Admin send retactiv, set the "E state".<br> 

Eventually, internal error conditions sent by sensors trigger the 'maintenance' transaction, which could transition the machine to state 'D' (not shown in the picture). <br>
'D' is a 'maintenance' or error state.<br>
From 'D', the 'return to delivery' transaction could set the machine to the 'C' state.<br>
Or, if the abnormal situation is not resolved, the machine should return to the 'A' state or another exception state.
<br>
**This is the end of flow of transactions and states for the Vending Machine example.**





