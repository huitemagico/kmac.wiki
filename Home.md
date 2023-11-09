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
## Code version of "Deliverable 1 stage":
https://github.com/huitemagico/kmac/tree/main/contracts/kmac1a

Brief Description: Design, coding, and documentation of functional code components.

This include the following features:

## Deliverable 1:Security Role-Based Access Control
### - 1 kmac 1.1  'Allow List' Implementation
The kmac version for the stage "Deliverable 1", implements basic role management, an instance of Allow list. 
There are two types of users: (1) the 'kreator,' who is the contract administrator, and (2) the 'user ("buyer"),'
 who sends FSM (Finite State Machine) "buyer"(user) transactions. 

### kreator duties
(a) Init the contract. Initially, the 'kreator' must "initialize the contract".
This means sending "set kreator key" (and eventually "reset") transactions.
These transactions are using the 'storagekreatoraddress' administration transaction. 
Subsequently, all calls made by the 'kreator' to the contract must use this address. 

Please see details at the following chapters: "details of the kmac1* program" (pending) and "diagram of the kreator actions" (see below).
(kmac1* are the version kmac1a, ...etc).

#### The core init of the contract as FSM model
Actually, we can model the design of the "contract initialization" stage as an FSM. 
Please see the diagram "FSM init stage of the contract"
[FSM init stage of the contract](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram01.png)


(b) The 'kreator' also sends the address of a common user for setting this address in the contract. 

### buyer (common user)
The "buyer" role send "common user" transactions, referred to as 'buyer transactions'."
(pending explanation)

### Diagram of the kreator actions
![kreator and user actions Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmkreatorsetkaddr01.vpd.png)

### Explanation of the "Diagram of the kreator actions"
The kreator init the contract sending "set" kreator address. This must be "unique" at the life-cycle of the contract.
In this (deliverable 1) version, there is messages at the vector answer (return) of the contract.

## Deliverable 1:Design and coding
The kmac1 version has a single entry point, and transactions are validated based on whether they are administrative transactions that must be sent by the 'kreator' or user transactions.
More details at the script snippet.


## Deliverable 1:Modularity 
The kmac1 version has the "Implementation of an basic structure for internal and external functions".
The "core" (in kmac1) has internal functions (for testing).
The main external function is "coordinates", that implement the extensibilty feature. This way, the programmer who makes 
the setting for an specific FSM (*) fill the matrix signaling with this where there is not a flow (picture).

Deliverable requirement: "Incorporating parametric components with declarative functionality to enable the use of extensible functions with component reuse."
The filling of the matrix is an instance of "declarative programming". This is because there is no "logic" coded. The logic is in the "core".
## Deliverable 1: About the shells
 The following shells are basic development and test utility shell scripts.
 compi.sh for compiling
 bld.sh   for build
 identities.sh for set up the kreator identity to use for testing and get his public key.
 runk1.sh for run the contract
 (you must edit runk1.sh with the identity of kreator obtained by the identities.sh)


## Deliverable 1:Testing of the KMAC version with above explained modules
## Deliverable 1:How to measure completion of Deliverable 1:
Code and tests available in https://github.com/huitemagico/kmac
Announcement in Stellar Development Discord
Documentation published in dev.to and on KMAC github repository
Estimated date of completion: November 10 2023 (2 weeks from october 27, 2023)

# KMAC version list
## kmac alfa 1.0 november 02, 2023.

-contains a first coding for auth function
-accept 2 first parameters auth style

![kmac address diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacaddress03a.png)
Fig. kmac address diagram

## kmac1a beta 1.1 November 08, 2023.
Trx set and reset. Consolidation of the kreator duties.


# Index of images

# News log
###  Nov./01/2023 
important change in the structure : new folder contracts 
New file contracts/READ.ME , only purpose of explain components.
Not very defined goal.

###  Nov/02/2023 
Beginning with wiki :)

###  Nov/08/2023 
kmac1a version
https://github.com/huitemagico/kmac/wiki#deliverable-1-proof-of-concept-poc-for-design-pattern-implementation

