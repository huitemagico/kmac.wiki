# KMAC User Manual
 Rev December 12, 2023 Deliverable 2&3

  Note: the former version you could see at https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1-%22User-manual%22  is deprecated.
## About
 This page describes an overview of "what is" KMAC, and contains the documentation for the shells command for run and test the program "vending machine example".


## What is KMAC: The three views of KMAC.- 

The three views of KMAC are: The KMAC template, the KMAC Vending Machine model application example, and the extensions.

For a correct understanding of **'how to use'** KMAC, it is necessary to highlight that there are three views or contexts of the KMAC program.

### (a) The KMAC template. 
The context is the contract built with the SOROBAN library, and the intention to approach this context is a technical motivation. 
The programming of KMAC aims to be programming with design patterns, in such a way as to learn these design patterns with the SOROBAN Rust SDK library. Please see the chapter 'Design Patterns Used in KMAC.' 
For the overview of KMAC program, please see the chapter KMAC-technical description.

### (b) The example of the Vending Machine. 
This is the Proof of Concept (POC) of the KMAC template's feature, to be able to build a  system with the model of a Finite State Machine. 
In this view, the interest lies in **how the Vending Machine works** through the commands given to the contract and how the contract responds to these commands. 
To understand the 'sequence' of the Vending Machine system, one must first visualize the model with the diagram, (see diagram) and then input the commands and obtain the expected response.

### (c) How to extend the template.
The extensions, or how to leverage the template by 'extending' its functionality. 
This is the main objective of KMAC. In this view, it is necessary to understand **how to create 'new user functions'** in such a way that the 'core' of KMAC remains untouched. This way, we are leveraging the already tested code of the core, focusing on the 'business itself' of a new system. 
 Please see the details at chapter KMAC-extending user functions.
To achieve this, KMAC provides functions (from 7 to 15) that can be filled by the user constructor to build a new system. This is how the example of the Vending Machine has been constructed. From an architectural point of view, there are issues to address, such as defining the context passed to each function. This context includes the current state, the proposed state, and the user working on that transaction.

With this in consideration, the rest of the page talks about "The vending machine example".<br>

Note: Please read the description of the flow and transactions at [kmac2 Documentation](https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation)

# The vending machine example
## The vending machine example: The sequence of command shell transactions takeaways:

   | Command |Description  |
| --- | --- |
| kmac setup | [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)|
| cldrst.sh | Cold reset the machine|
| rstkadm.sh | Set the kreator address. Equivalent to "set" the machine. Not state change in this version.|
| svb1adr.sh| Set the buyer address. Equivalent to "activation" the machine. Not state change in this version.|
| selcofb.sh| Select coffee blend.|
| buypay.sh| Buyer payment.|
| retact.sh| Return to activation state. The vending machine is prepared for another buyer.|
| readcont.sh | See the values stored|

## The vending machine example: Details of transactions 
### Step 1: preparing the environment
For this, please see https://github.com/huitemagico/kmac/wiki/KMAC-Setup

### Step 2: Cold reset the contract
run cldrst.sh

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#runk31sh-output-explained)

### Step 3: see the initial values stores
readcont.sh

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#read-the-values-stored-at-storage--explanation)

### Step 4: Init the contract, send rstkadm.sh transaction
run the rstkadm.sh 

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#kreator-send-his-own-address-explained)


## Step 5: Init the buyer address
run the svb1adr.sh

## The vending machine example: Some Explanations

### read the values stored at storage readcont.sh: explanation
aiglesiasvera@tortola:~/aivwork/kmac/contracts/kmac2$ readcon*
Read key COUNTER network AIVNET
Id en .soroban=
CAB2IUGYA6H2WQAIRKQH3AL6WCIMWTYEMK3GFFCWJUON2Z5BQW3RNUA5
-rw-rw-r-- 1 aiglesiasvera aiglesiasvera   57 dic  2 14:24 .soroban/kmac2-id

.soroban/network:
total 12
drwxrwxr-x 2 aiglesiasvera aiglesiasvera 4096 dic  2 14:19 .
drwxrwxr-x 3 aiglesiasvera aiglesiasvera 4096 dic  2 14:19 ..
-rw-rw-r-- 1 aiglesiasvera aiglesiasvera  109 dic  2 14:19 AIVNET.toml
COUNTER,7,2937313
REad key B1STAD 
B1STAD,"""GBGC5LMJOTEYRHND7AY3GMDNTQPHJ22WMUMWKVBD7D746MLAN3OGVXRP""",2938146
Read key MCSTAT
MCSTAT,"""C""",2937313
Read key KSTADR
KSTADR,"""GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF""",2938144
The sequence is:
cldrst.sh --> cold reset, state ----->A
rstkadm.sh ---> reset adm key, state ---->B
svb1adr.sh ---> save buyer address, state ---->C
selcofb.sh ---> select coffee blend, state -->E
buypay.sh ---> buyer paymente, state ---> F
retact.sh ---> return to active, state ---->C

KSTADR,"""GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF"""   
(shows the value of the kreator address. This means that the contract has already been initialized)
COUNTER,506
(shows a counting number, doesnt matter for this version)
B1STAD,"""GA2YUQ7TWIAA6SBUP6TRN5NVQXCP2VMBJY3FYX4NSWS4PGTEBNOJNE5L"""
(shows the value of buyer address)
MCSTAT,"""A"""
(shows the state of the contract. A is the very initial state. In this version I have no implemented more transactions...see
paragraph "Transactions Implemented")


### kreator send his own address: explained

**The creator has stored their address (for the first or subsequent times) in the storage.**

### The admin transactions and the FSM Diagram
![VMP transactions](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

"Diagram of the Finite State Machine of KMAC"

Considering the state A (see above) of the contract, this trx must put the contract in the next state.
Run the runk1.sh gives the following:

[7,512,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","savekad","savekad","KeyExists","bad trx!(err panic) KeyExists","trueley22","(savekadmessage)KSTADR existed!-panic?","trueley22","(savekad)stored==new (bad flow of init?)","trueley22","azulblu","savekad"],true,1,2,9999,6,7,8]

The output explained:
   | Output message |Description  |
| --- | --- |
| 7,512,0,2  | doesnt matter at this version.|
| "savekad","savekad" |former and current transaction|
| "KeyExists" | main condition detected by the program, in this case, means that the kreator already has a key at the storage.|
| "bad trx!(err panic) KeyExists","trueley22","(savekadmessage)KSTADR existed!-panic?","trueley22","(savekad)stored==new (bad flow of init?)","trueley22","azulblu","savekad"],true,1,2,9999,6,7,8 | bunch of log messages and other conditions, useful for Developer |



## readcont shell shows: explained
KSTADR,"""GB4QRIXKO4K3QTQFPMFLJ7MSIDIWCBOYSK6C7Q43KJZZ7BX5IB4H74LF"""
COUNTER,512
B1STAD,"""GA2YUQ7TWIAA6SBUP6TRN5NVQXCP2VMBJY3FYX4NSWS4PGTEBNOJNE5L"""
MCSTAT,"""A"""

**KSTADR shows the value of kreator address**
**MCSTAT shows the value of the current state of the contract**

## cld*.sh output explained:

$ cld*
[6,12,9999,9999,["MATRIXNUM INIT end.","COREFUNCMAT end.","GET FN NUM END","Fn 1","???","???","???","kmac2=deliverable2='beta' 2.0 December 02-2023-1155","retactiv","cldrst","sbool1","trueley22","trueley22","trueley22","trueley22","trueley22","trueley22","green","cldrst"],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

In this case the transaction was "cldrst" (cold reset) and the current state of the contract is "A".

At the picture above "Diagram of the Finite State Machine of KMAC",  the state "A" is the "formal" initial state of the machine.

##rstkadm.sh output explained:

$ rstk*
[7,13,9999,9999,["MATRIXNUM INIT end.","COREFUNCMAT end.","GET FN NUM END","Fn 2","Trx rstkadm ok","???","???","kmac2=deliverable2='beta' 2.0 December 02-2023-1155","cldrst","rstkadm","(srstkadm)KSTADR existed!-panic?","B","trueley22","trueley22","trueley22","trueley22","trueley22","green","rstkadm"],[2,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

In this case the trx was "rstkadm" means "reset administrator key".




