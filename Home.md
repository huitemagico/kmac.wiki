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
## Date of delivery: November 11, 2023
## Code version of "Deliverable 1 stage":
https://github.com/huitemagico/kmac/tree/main/contracts/kmac1

# Achievements of this deliverable:
## Allow list: The program implement two roles, administrator (kreator) and normal user (buyer).

## Design and coding: The deliverable 1 version has almost complete the design of the final product,
mainly the expansible components, the parametric functionality, external and internal functions.

## Modularity: there is a basic modularity of the main program. This is necesary to refine, mainly at the 
main program, treating to minimize coding,and coding functions.

## Shell scripts for testing the contract: the concept is acomplished, and the purpose of the shells
(in this version and future versions) are defined.
 
Please see the details of the achievements on the next paragraphs.

## Naming and explanation of this documentation
The main parts of the "Deliverable 1", are named 1.1, 1.2... etc:

# 1.1 Deliverable Part 1: Security Role-Based Access Control
## 1.1 'Allow List' Implementation

The kmac version for the "Deliverable 1" stage implements basic role management (with two roles and two users) as an instance of an Allow list.

Explanation: This system comprises two types of users:

    The 'kreator' – acting as the contract administrator.
    The 'user' (referred to as "buyer"), responsible for sending "buyer" transactions.

## About the Kreator and Kreator's Duties

## (a) Kreator Duty (1): Initializing the Contract

    The 'kreator' must initiate the contract by sending "set kreator key" (and possibly "reset") transactions using the 'storagekreatoraddress' administration transaction.
    Subsequently, all contract calls made by the 'kreator' must use this address.

## Documentation regarding Roles and Allow List Implementation

    CLI commands are used to create the address associated with the user 'kreator' (refer to the snippet in the shell program runk1.sh), which returns the associated address.
    The program kmac possesses a unique entry point; thus, all transactions, irrespective of their user (address) origin, pass through this main entry point.

The correct order for the kreator's transactions is:

    Generate the kreator's address via CLI.
    Incorporate the kreator's address in the shell responsible for sending the 'setting of the kreator address' transaction.
    Submit this transaction to the contract.

It's crucial that the kreator is the first to send this transaction. Otherwise, a user could submit the transaction and be recorded with their address as the 'kreator.'

Note about the design and modularity: Even the kreator's transactions, originally considered part of the core in a non-extensible manner, now follow the same design as the user transactions. This design allows for the extension of the sequence of transactions for contract initialization and administrative transactions when the contract is in a normal regimen, by simply updating the "external" module called "mimodulo."

Please refer to the explanation of the "Diagram of Kreator Actions" (see below). (e.g., kmac1* versions: kmac1a, etc.)
## The Core Initialization of the Contract as an FSM Model

Regarding the initialization: The design of the "contract initialization" stage can be modeled as an FSM. View the diagram "FSM init stage of the contract" [here](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram01.png).

## (b) Kreator Duty (2): Setting the Buyer Address

    The 'kreator' also sets the address of a common user within the contract.

## Diagram of Kreator Actions

Explanation of the "Diagram of Kreator Actions"

The kreator initiates the contract by sending the "set" kreator address, which must be "unique" during the contract's lifecycle. 

## About the Buyer

The "buyer" role sends "common user" transactions referred to as 'buyer transactions.' 
These transactions exist in the "normal state" of the contract. (Refer to the diagram "FSM init stage of the contract" [here](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram01.png)).

## 1.2 Deliverable 1 Part 2: Design and Coding

The kmac version for the "Deliverable 1" stage features a single entry point. This means that is necessary the validation of the transactions based on whether they are administrative (kreator) transactions, to be sent by the 'kreator,' or "buyer" (user) transactions. 
At this version, the program doesnt use the require_auth instruction. 

The security is based on (a) the order of the transactions (first are the kreator transactions for initialization of the contract) (b) For critical transactions (SET, RESET, etc) the program read the former address of the kreator from the storage. 
Is necessary that the address of the current user (acting as kreator) and his stored address be equal. 

### Issues and challenges: 
User Validation: In the upcoming project stage, I will conduct testing and consider implementing the 'require_auth' instruction.
Coding: Enhance the output quality by providing more detailed information on the program's return values. Identify and clean up the variables in the output.
Subprograms: Organize the core code by potentially integrating functions.
Warnings: There are several warnings that require resolution.
GitHub-Identified Vulnerabilities:
Upon pushing to GitHub, the following message appears:
"Remote: GitHub has detected 2 vulnerabilities on the default branch of huitemagico/kmac (2 moderate). To learn more, visit:
Remote: https://github.com/huitemagico/kmac/security/dependabot"
This issue needs addressing.


## 1.3 Deliverable 1 Part 3: Modularity

The kmac version for the "Deliverable 1" stage includes the "Implementation of a basic structure for internal and external functions." 

The "core" in kmac comprises internal functions for testing, while the primary external function, "coordinates," implements the extensibility feature. This allows the programmer, who sets up a specific FSM (*), to fill the matrix indicating flow (pending picture).

### Issues and challenges: 
Regarding the external functions, create comprehensive documentation for utilizing the parametric feature of kmac. 
This involves defining the flow of the FSM by filling the matrix and integrating the functions for both users and the kreator into another matrix. 
Although this feature is **operational** in the deliverable 1 version, it requires cleaning up and additional documentation.

## 1.4 Deliverable 1 Part 4: Extensible Functions

Per the requirement, the program has to "Incorporate parametric components with declarative functionality to enable the use of extensible functions with component reuse." 

The filling of the matrix that represent the flow of the FSM, is an instance of "declarative programming" because there is no "logic" coded. The program's logic resides in the "core," and it's advisable not to modify this "core" code.
Besides this, the external module can contain the "Functions Matrix", where the user AND the kreator defines their transactions.

### Issues and challenges: 
Already mentioned, documentation and cleaning. 
Make better use of RUST specific instructions related to pack functions and objects.

## 1.5 Deliverable 1 Part 5: About the Shells

The following shells are basic development and test utility shell scripts:
    | Shell | Description |
| --- | --- |
| compi.sh| Compiles the code. |
| bld.sh |Builds the project.|
| identities.sh | Sets up the kreator identity for testing and retrieves their public key.|
| runk1.sh | Sends "savekad" (saves the kreator address, equivalent to "set").  |
| ... |Note: Modify runk1.sh with the kreator's identity obtained from identities.sh.|
| read* | Displays the values stored in the storage. |

     



### Issues and challenges: 
The next version will provide clearer descriptions for each shell script's functionality.
The shell scripts can demonstrate the program's flow in detail. Therefore, I need to assemble a comprehensive set of shell scripts to accomplish this."


## 1.6 Deliverable 1 part 6: Testing the KMAC version with the modules explained above.
First step is preparing the environment.
For this, please see the chapter 
(1) reading the stored values:
$ read* (see shell read*) 
KSTADR,"""GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF"""   
(shows the value of the kreator address. This means that the contract has already been initialized)
COUNTER,506
(shows a counting number, doesnt matter for this version)
B1STAD,"""GA2YUQ7TWIAA6SBUP6TRN5NVQXCP2VMBJY3FYX4NSWS4PGTEBNOJNE5L"""
(shows the value of buyer address)
MCSTAT,"""A"""
(shows the state of the contract. A is the very initial state. In this version I have no implemented more transactions...see
paragraph "Transactions Implemented")

(2) kreator send his own address
Considering the state A (see above) of the contract, this trx must put the contract in the next state.
Run the runk1.sh gives the following:

[7,512,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","savekad","savekad","KeyExists","bad trx!(err panic) KeyExists","trueley22","(savekadmessage)KSTADR existed!-panic?","trueley22","(savekad)stored==new (bad flow of init?)","trueley22","azulblu","savekad"],true,1,2,9999,6,7,8]

The output explained:
7,512,0,2 : doesnt matter at this version.

kmac1b=deliverable1='prod' 2.0 Nov102023- : name of the version

"savekad","savekad": former and current transaction.

"KeyExists" : main condition detected by the program, in this case, means that the kreator already has a key at the storage

"bad trx!(err panic) KeyExists","trueley22","(savekadmessage)KSTADR existed!-panic?","trueley22","(savekad)stored==new (bad flow of init?)","trueley22","azulblu","savekad"],true,1,2,9999,6,7,8 : bunch of several log messages and other conditions. 

The takeaways of this transaction is that the kreator store (again) his address at the storage.

 read* shell shows: 
KSTADR,"""GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF"""
COUNTER,512
B1STAD,"""GA2YUQ7TWIAA6SBUP6TRN5NVQXCP2VMBJY3FYX4NSWS4PGTEBNOJNE5L"""
MCSTAT,"""A"""


runk31.sh gives the following:
[6,515,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","savekad","cldrst","cldrst","A","trueley22","trueley22","trueley22","trueley22","cldrst","azulblu","cldrst"],true,1,2,9999,6,7,8]
In this case the transaction was "cldrst" (cold reset) and the current state of the contract is "A".

runb1.sh gives:

[7,518,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","cldrst","svb1adr","trueley22","trueley22","trueley22","trueley22","trueley22","trueley22","trueley22","azulblu","svb1adr"],true,1,2,9999,6,7,8]

In this case the trx was "svb1adr" means "set buyer address".





## 1.7 Deliverable 1 part 7:How to measure completion of Deliverable 1:

Code and tests available in https://github.com/huitemagico/kmac
Announcement in Stellar Development Discord (pending)
Documentation published in dev.to (pending) and on KMAC github repository
Estimated date of completion: November 10 2023 (2 weeks from october 27, 2023)

## 1.8 Deliverable 1: Errors
### error: HostError: Error(Storage, MissingValue)
DebugInfo not available

Running runk1.sh immediately after generating the wasm may result in this error showed above.
Solution: 
1. run identities.sh
2. copy the first address to "user" field in runk1.sh (see code example below)
soroban contract invoke \
    --source kreator \
    --wasm target/wasm32-unknown-unknown/release-with-logs/kmac1b.wasm \
    --id 1 \
    -- \
    kmac\
     --user GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF     \
    --value 2 \
    --message "savekad" \
    --buyer "GBGC5LMJOTEYRHND7AY3GMDNTQPHJ22WMUMWKVBD7D746MLAN3OGVXRP" \
    --sender  "kreator"
3. run runk1.sh again

# KMAC deliverable 1 "user manual"

# Index of images
![kmac address diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacaddress03a.png)
Fig. kmac address diagram


# News log
###  Nov./01/2023 
important change in the structure : new folder contracts 
New file contracts/READ.ME , only purpose of explain components.

###  Nov/02/2023 
Beginning with wiki :)

###  Nov/08/2023 
kmac1a version
https://github.com/huitemagico/kmac/wiki#deliverable-1-proof-of-concept-poc-for-design-pattern-implementation

