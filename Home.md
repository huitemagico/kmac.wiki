# KMAC wiki
This is a dynamic set of notes for the KMAC project.
## Hurry?
For the reader in a hurry (or connoisseur), please go to the deliverables chapter.
https://github.com/huitemagico/kmac/wiki#deliverables
## What is KMAC?
KMAC is the project for building a contract, with the SOROBAN-SDK tools.
## For what?
KMAC implements a Finite State Machine template with the purpose of simplifying new developments using this pattern.
## How do we build KMAC?
KMAC  use well-known design patterns to practice these features and provide with that, easily understandable and reusable components.
## About the architecture?
KMAC providing extensible functions capabilities. 

See the next image "KMAC architecture diagram"

![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)


You can find the initial idea :-) and explanations in the following document:
[kmac Architecture Document](https://github.com/huitemagico/kmac/blob/main/kmac_techArchDoc.pdf)
But the updated versions are in this wiki.

## For installing the environment "from Zero" 
I have a document related to the 'father' project 'echo2'.
Please refer to this document to find instructions on how to set up the environment for running KMAC.
[echo2 tutorial Document](https://github.com/huitemagico/echo2/blob/rama1/echo2tutorial.pdf)
 


#  Purpose of this WIKI: 
The purpose is to maintain easily updatable documentation that explain features, challenges, and issues for each version of KMAC.

##  Target Audience
 a. The KMAC development team

 b. Individuals interested in knowing some technical aspect of the development process

 c. Individuals interested in understanding the process of updating deliverables.

## Content:
   List of KMAC versions with their respective characteristics
   Deriverables documentation
   Index of images
   News log

# Deliverables
 This chapter provide details of how the "project KMAC" acomplish the requirement deliverables list.
 Please see the requirement at the following link:
[Deliverables](https://github.com/huitemagico/kmac/blob/main/README.md#deliverables)

# Deliverable 1: Proof of Concept (POC) for Design Pattern Implementation
## Date of delivery: November 10, 2023
## Code version of "Deliverable 1 stage":
https://github.com/huitemagico/kmac/tree/main/contracts/kmac1a
Brief Description: Design, coding, and documentation of functional code components.
## Achievements of this deliverable:
-Allow list: The program implement two roles, administrator (kreator) and normal user (buyer).
-Design and coding: The deliverable 1 version has almost complete de design of the final product,
mainly the expansible components, the parametric functionality, external and internal functions.
-Modularity: there is a basic modularity of the main program. This is necesary to refine.
-Shell scripts for testing the contract: the concept is acomplished, and the purpose of the shells
(in this version and future versions) are defined.
 Please see the details of the achievements on the next paragraphs.

## Naming and explanation of this documentation
The main parts of the "Deliverable 1", are named 1.1, 1.2... etc:

## 1.1 Deliverable part 1 :Security Role-Based Access Control
## kmac 1.1  'Allow List' Implementation
The kmac version for the stage "Deliverable 1" (https://github.com/huitemagico/kmac/wiki#code-version-of-deliverable-1-stage), implements  an instance of Allow list, as a basic role management 
There are two types of users: (1) the 'kreator,' who is the contract administrator, and (2) the 'user ("buyer"),'
 who sends FSM (Finite State Machine) "buyer"(user) transactions. 

### About the kreator
#### kreator duties
(a) kreator duty (1) : Init the contract. Initially, the 'kreator' must "initialize the contract".
This means sending "set kreator key" (and eventually "reset") transactions.
These transactions are using the 'storagekreatoraddress' administration transaction. 
Subsequently, all calls made by the 'kreator' to the contract must use this address. 
#### Documentation about the roles and Allow list implementation.
With CLI commands, the address associated with the user 'kreator' is created (see snippet of program in shell runk1.sh). 
This shell returns the address associated with the user 'kreator'. 
The program kmac has a unique entry point, meaning all transactions, regardless of the user (address) they come from, go through the main entry point. 

The correct order of the kreator's transactions is: 
(1) generate the kreator's address via CLI. 
(2) incorporate the kreator's address in the shell that sends the 'setting of the kreator address' transaction. 
(3) Send this transaction to the contract. 

In this way, as mentioned, it is crucial that the kreator should be the first to send this transaction; otherwise, a user could submit the transaction and be recorded with their address as the 'kreator'.

Please see details at the following chapters: "details of the kmac1* program" (pending) and "diagram of the kreator actions" (see below).
(kmac1* are the version kmac1a, ...etc).

#### The core init of the contract as FSM model
About the init: Actually, we can model the design of the "contract initialization" stage as an FSM. 
Please see the diagram "FSM init stage of the contract"
[FSM init stage of the contract](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram01.png)


(b) kreator duty (2) : Set the buyer address. The 'kreator' also set the address of a common user for setting this address in the contract. 

### Diagram of the kreator actions
![kreator and user actions Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmkreatorsetkaddr01.vpd.png)

### Explanation of the "Diagram of the kreator actions"
The kreator init the contract sending "set" kreator address. This must be "unique" at the life-cycle of the contract.
In this (deliverable 1) version, there is messages at the vector answer (return) of the contract.

### About the buyer
The "buyer" role send "common user" transactions, referred to as 'buyer transactions'."
This transactions are living at the "normal state" of the contract. (see the diagram "FSM init stage of the contract"
[FSM init stage of the contract](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram01.png)


## 1.2 Deliverable 1 part 2:Design and coding
The kmac version for the stage "Deliverable 1" (https://github.com/huitemagico/kmac/wiki#code-version-of-deliverable-1-stage),
has a single entry point, and the transactions are validated based on whether they are administrative (kreator) transactions (that must be sent by the 'kreator') or "buyer" (user) transactions.
More details at the script snippet.


## 1.3 Deliverable 1 part 3:Modularity 
The kmac version for the stage "Deliverable 1" (https://github.com/huitemagico/kmac/wiki#code-version-of-deliverable-1-stage),
has the "Implementation of an basic structure for internal and external functions".
The "core" (in kmac) has internal functions (for testing).
The main external function is "coordinates", that implement the extensibility feature. 
This way, the programmer who makes the setting for an specific FSM (*) fill the matrix signaling with this where there is not a flow (pending picture).

## 1.4 Deliverable 1 part 4: Extensible functions
As says the requirement,(the program has to)  "Incorporating parametric components with declarative functionality to enable the use of extensible functions with component reuse."
The filling of the matrix is an instance of "declarative programming". This is because there is no "logic" coded. 
The logic is in the "core" of the program, and the code of the core, is not necesary to modify. (better NOT modify)

## 1.5 Deliverable 1 part 5: About the shells
 The following shells are basic development and test utility shell scripts.
 compi.sh for compiling
 bld.sh   for build
 identities.sh for set up the kreator identity to use for testing and get his public key.
 runk1.sh for run the contract
 (you must edit runk1.sh with the identity of kreator obtained by the identities.sh)


## 1.6 Deliverable 1 part 6:Testing of the KMAC version with above explained modules

## 1.7 Deliverable 1 part 7:How to measure completion of Deliverable 1:

Code and tests available in https://github.com/huitemagico/kmac
Announcement in Stellar Development Discord (pending)
Documentation published in dev.to (pending) and on KMAC github repository
Estimated date of completion: November 10 2023 (2 weeks from october 27, 2023)

# KMAC version list
This wiki chapter gives an overview of the main features of each version.
## kmac alfa 1.0 november 02, 2023.

-contains a first coding for auth function
-accept 2 first parameters auth style

![kmac address diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacaddress03a.png)
Fig. kmac address diagram

## kmac1a beta 1.1 November 08, 2023.
Trx set and reset. Consolidation of the kreator duties.


# Index of images
(pending)

# News log
###  Nov./01/2023 
important change in the structure : new folder contracts 
New file contracts/READ.ME , only purpose of explain components.

###  Nov/02/2023 
Beginning with wiki :)

###  Nov/08/2023 
kmac1a version
https://github.com/huitemagico/kmac/wiki#deliverable-1-proof-of-concept-poc-for-design-pattern-implementation

