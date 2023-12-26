KMAC Deliverable 1 "User manual"
 
NOTE: At December 03, this chapter become obsolete.
Please refer to User Manual at [Run Trial (Final delivery version)](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual))

# KMAC User Manual
 Rev 11-12-2023 Deliverable 1
## About
 This page contains the documentation for run and test the program.
## The sequence of transactions takeaways:

   | Command |Description  |
| --- | --- |
| kmac setup | [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)|
| runk31.sh | Cold reset the machine|
| runk1.sh | Set the kreator address. Equivalent to "set" the machine. Not state change in this version.|
| runb1.sh| Set the buyer address. Equivalent to "activation" the machine. Not state change in this version.|
| readcont.sh | See the values stored|

# Details of transactions 
### Step 1: preparing the environment
For this, please see https://github.com/huitemagico/kmac/wiki/KMAC-Setup

### Step 2: Cold reset the contract
run runk31.sh

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#runk31sh-output-explained)

### Step 3: see the initial values stores
readcont.sh

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#read-the-values-stored-at-storage--explanation)

### Step 4: Init the contract, send savekadd transaction
run the runk1.sh (obtained at setup stage)

[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#kreator-send-his-own-address-explained)


## Step 5: Init the buyer address
run the runb1.sh 

# Explanations

## read the values stored at storage : explanation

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
![kmac deliverable1 FSM](https://github.com/huitemagico/kmac/blob/main/pictures/kmacdel1fsm1.png)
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

## runk31.sh output explained:

[6,515,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","savekad","cldrst","cldrst","A","trueley22","trueley22","trueley22","trueley22","cldrst","azulblu","cldrst"],true,1,2,9999,6,7,8]

In this case the transaction was "cldrst" (cold reset) and the current state of the contract is "A".

At the picture above "Diagram of the Finite State Machine of KMAC",  the state "A" is the "formal" initial state of the machine.

##runb1.sh output explained:

[7,518,0,2,["kmac1b=deliverable1='prod' 2.0 Nov102023-","cldrst","svb1adr","trueley22","trueley22","trueley22","trueley22","trueley22","trueley22","trueley22","azulblu","svb1adr"],true,1,2,9999,6,7,8]

In this case the trx was "svb1adr" means "set buyer address".




#  Errors
This chapter displays some errors that may eventually appear:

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

