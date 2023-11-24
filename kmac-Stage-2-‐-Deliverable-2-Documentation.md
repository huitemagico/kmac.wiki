About this page

This is the documentation page for "kmac Stage 2 - Deliverable 2 Documentation".

The Stage 2 build and deliver all the process of one example of FSM, specifically an "Vending Coffee Machine" model.

Overview
For the explanation of the FSM model , refer to Wikipedia.
For the KMAC model, see 

Vending Machine Model.
See the picture 
Step Init: the kreator initialize the contract, with this the contract state will be state "C", "Normal buyer state".
Step Normal buyer: The buyer send the "Blend selection" directing the machine to state "E", "Waiting Payment".
From the Waiting Payment state, the machine can go to mainly two states. If the buyer pays, this drive the machine to state "F", "giving the coffe". The normal transition from "F" state is return to state "C". The transaction for this is an "Supervisor Operation", transaction sended by Kreator (or Admin Supervisor) after the sensor of the machine send the signal that indicates that the cofee been served.
Error conditions send by sensors can transfer the machine to "G", error state, from which can go to "C", or another exception state.
Note: the kmac implements the transitions indicated in the diagram with blue color. See figure.
