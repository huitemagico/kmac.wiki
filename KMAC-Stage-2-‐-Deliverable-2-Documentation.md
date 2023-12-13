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


### The table of transactions and states


| Actor|stage| Transaction Name |Action|Initial State| Final State|
| --- | --- |--- |--- |--- |--- |
| Admin|setup |cldrst | "Cold reset". Set the machine at A state|doesnt matter| A |
| Admin|setup |rstkadm | "Set key of admin" Set the admin address into the storage. Set the machine a "B" state|A|B|
| Admin|setup| svb1adr | "Set the buyer address" into the storage. Set the "C" state|B|C|
| Admin|int| retact | "Return to activ", Set C state again, after coffee delivery (internal trx*)|F|C|
| Admin|int| maint | "Maintenance" Set the machine at D state |F|D|
| Admin|int| outofs | "Out of service". Set the machine at A state |doesnt matter|A|
| Buyer|normal cycle |selcofb |Select coffee blend |C|E|
| Buyer|normal cycle |buypay |Buyer pays  |E|F|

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


To understand the transactions, refer to the diagram above.
 "no state" : the contract has been built and deployed recently.
 Administrator send cldrst trx.
 "A state": accepts cldrst again or rstkadm trx.
 rstkadm trx set the "B state".
 Admin send svb1ad trx, set the "C state".
 Buyer send selcofb trx. (The buyer sends the 'Blend selection,' instructing the machine to transition to state 'E,' 'Waiting Payment.' )
From the 'Waiting Payment' state, the machine can transition to two main states. 
 Buyer send buypay trx.
 If the buyer pays, the machine moves to state 'F,' 'giving the coffee.' 
The normal transition from state 'F' is to return to state 'C.' 
The transaction for this involves a 'Supervisor Operation,' a transaction sent by the Creator (or Admin Supervisor) after the machine's sensor signals that the coffee has been served. 
 Admin send retactiv, set the "E state".

Error conditions sent by sensors can transfer the machine to 'G,' (not shown at the picture) an error state, from which it can go to 'C' or another exception state.

## Table of diagrams
I have drawn several diagrams throughout the development process. The table below could serve as an index for related themes and diagrams.

| Theme  | Url| 
| --- | --- |
| View of the buyer process| [kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)|
| Deliverable 1 page |[kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1)|
| Deliverable 1 |[kmac deliverable1 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacdel1fsm1.png)|
| Deliverable 2 |[kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)|
| Architecture Diagram |[kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)|
| Vending machine FSM Diagram |[Vending Machine FSM Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)|




