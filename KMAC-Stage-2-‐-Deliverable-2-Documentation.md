## About this page
Rev. December 12, 2023
This is the documentation page for 'kmac Stage 2 - Deliverable 2 Documentation.'

The Stage 2 build encompasses the entire process of one example of Finite State Machine (FSM), specifically a model for a 'Vending Coffee Machine.'

### Important note:
 For explanation about the "Three views of KMAC" that chapter at [KMAC User Manual](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual).
With this in consideration, the rest of this page explain  the "example of the Vending Machine".
 
## The "example of the Vending Machine" as the Proof of Concept (POC) of the KMAC

KMAC serves as a **model and template for building examples** of systems that can be constructed with a 'Finite State Machine' model.
So, it is useful to present KMAC with a system.

This system is the **'Vending Machine Model,'** which is explained in the following paragraphs.



## The complete Vending Machine Process (VMP) as POC of the KMAC
### Actors and transactions
 The actors of the Vending Machine Process are:  (a) The administrator (b) the buyer.

### The table of transactions and states
| Actor| Transaction Name |Action|Initial State| Final State
| --- | --- |--- |--- |--- |
| Administrator of the VMP| cldrst | "Cold reset". Set the machine at A state|doesnt matter| A 
| Administrator of the VMP| rstkadm | "Set key of admin" Set the admin address into the storage. Set the machine a "B" state|A|B|
| Administrator of the VMP| svb1adr | "Set the buyer address" into the storage. Set the machine a "C" state|B|C|
| Administrator of the VMP| retact | "Return to activ", Set C state again, after coffee delivery (internal trx*)|F|C|
| Administrator of the VMP| maint | "Maintenance" Set the machine at D state |F|D|
| Administrator of the VMP| outofs | "Out of service". Set the machine at A state |doesnt matter|A|
| Buyer |selcofb |Select coffee blend |C|E|
| Buyer |buypay |Buyer pays  |E|F|

### The 'Business' View

(1) The administrator (sometimes referred to as Kreator in KMAC) is responsible for setting up the machine. 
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

### The admin transactions and the FSM Diagram
![VMP admin transactions]https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram09.png


Understanding the administrator transactions, refer to the diagram above.
 "no state" : the contract has been built and deployed recently.
 Administrator send cldrst trx.
 "A state": accepts cldrst again or rstkadm trx.
 rstkadm trx set the "B state".
 Admin send svb1ad trx, set the "C state".
 Buyer send selcofb trx.
 Buyer send buypay trx.
 Admin send retactiv, set the "E state".


## Step Init:
This is the Stage (I) The Core Initialization of the Contract: The admin transactions
The administrator ("kreator") initializes the contract. This action sets the machine state to 'C,' the 'Normal buyer state.'

## Step Normal Buyer:
This is the Stage (II)

The buyer sends the 'Blend selection,' instructing the machine to transition to state 'E,' 'Waiting Payment.' 

From the 'Waiting Payment' state, the machine can transition to two main states. 

If the buyer pays, the machine moves to state 'F,' 'giving the coffee.' 
The normal transition from state 'F' is to return to state 'C.' 
The transaction for this involves a 'Supervisor Operation,' a transaction sent by the Creator (or Admin Supervisor) after the machine's sensor signals that the coffee has been served. 

Error conditions sent by sensors can transfer the machine to 'G,' an error state, from which it can go to 'C' or another exception state.

** Note: The kmac implements the transitions indicated in the diagram with a blue color. Refer to the figure.**
## Table of diagrams
I have draw several diagrams through de development process.

| Theme  | Url| 
| --- | --- |

| View of the buyer process| [kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)|
| Deliverable 1 |[kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1)|


You can also review the details of the first deliverable on the [KMAC Deliverable 1 page](https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1).


![kmac deliverable1 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacdel1fsm1.png)
### Stage (II)  The Buyer process 
See 
![kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)
### Stage (II)  The Buyer process 
See 
![kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)

Fig.2 This diagram shows the "buyer process". The "Kreator flow" indicates the Stage I.



Fig.1 This diagram above shows the "process".
 See the explanation at https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1
