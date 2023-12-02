## About this page

This is the documentation page for 'kmac Stage 2 - Deliverable 2 Documentation.'

The Stage 2 build encompasses the entire process of one example of Finite State Machine (FSM), specifically a model for a 'Vending Coffee Machine.'

## Overview:
 For an explanation of the FSM model, please refer to Wikipedia: [Finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine).

You can also review the details of the first deliverable on the [KMAC Deliverable 1 page](https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1).
## What is the Proof of Concept (POC) of the KMAC?

As KMAC serves as a model and template for building examples of systems that can be constructed with a 'Finite State Machine' model, it is useful to present KMAC within a system.

This system is the 'Vending Machine Model,' which is explained in the following paragraphs.



## The complete Vending machine process as POC of the KMAC
### Stage (I) The Core Initialization of the Contract
![kmac deliverable1 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacdel1fsm1.png)

Fig.1 This diagram above shows the "kreator process".
 See the explanation at https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1

### Stage (II)  The Buyer process 
![kmac2 deliverable2 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacbuyerfsm01.png)

Fig.2 This diagram shows the "buyer process". The "Kreator flow" indicates the Stage I.

## Step Init:
This is the Stage (I) The Core Initialization of the Contract
The creator initializes the contract. This action sets the machine state to 'C,' the 'Normal buyer state.'

## Step Normal Buyer:
This is the Stage (II)

The buyer sends the 'Blend selection,' instructing the machine to transition to state 'E,' 'Waiting Payment.' 

From the 'Waiting Payment' state, the machine can transition to two main states. 

If the buyer pays, the machine moves to state 'F,' 'giving the coffee.' 
The normal transition from state 'F' is to return to state 'C.' 
The transaction for this involves a 'Supervisor Operation,' a transaction sent by the Creator (or Admin Supervisor) after the machine's sensor signals that the coffee has been served. 

Error conditions sent by sensors can transfer the machine to 'G,' an error state, from which it can go to 'C' or another exception state.

** Note: The kmac implements the transitions indicated in the diagram with a blue color. Refer to the figure.**

