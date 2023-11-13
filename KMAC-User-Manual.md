# KMAC User Manual
 Rev 11-12-2023 Deliverable 1
## About
 This page contains the documentation for run and test the program.

## Main chapter of the utilities shell
### shell readcont 
Contains the following instructions:
soroban contract read --id 1 --key KSTADR
soroban contract read --id 1 --key COUNTER
soroban contract read --id 1 --key B1STAD
soroban contract read --id 1 --key MCSTAT

## Step 1: preparing the environment
For this, please see the chapter "setup the environment"

## Step 2: cargo, build the contract
https://github.com/huitemagico/kmac/wiki/KMAC-Setup#cargo-build-and-run

## Step 3: Run the identities shell
## Step 4: editing the runk1 shell
5 . runk1 for store the kreator address
6. Understand the output

$ read the values stored at storage (see shell read*) 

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




##  Errors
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

