# KMAC Setup
Rev. 11-11-2023
## About
This page contains the steps for installing, run and test the program.
The shell scripts should be updated to the current version.

## Environment setup 
 Please refer to this document to find instructions on how to set up the environment for running KMAC.
[echo2 tutorial Document](https://github.com/huitemagico/echo2/blob/rama1/echo2tutorial.pdf)

## Download the code from github 
Last version is https://github.com/huitemagico/kmac/tree/main/contracts/kmac1

## cargo, build and run.

(1) cargo test -- --nocapture

(2) soroban contract build --profile release-with-logs

(3) identities setup:

We need to set up some identities to use for testing and get their public keys: <br />
soroban config identity generate kreator && \

soroban config identity generate buyer && \

soroban config identity address kreator && \

soroban config identity address buyer

(4) copy the kreator address in the following instruction at the "user":

soroban contract invoke \
    --source kreator \
    --wasm target/wasm32-unknown-unknown/release-with-logs/kmac1b.wasm \
    --id 1 \
    -- \
    kmac\
     --user GBSWHN23BZS5PGFMTYOZJ5QE77X7E7B4OMENPXKFD3BY6CUOTAW5BMA3     \
    --value 2 \
    --message "savekad" \
    --buyer "GBGC5LMJOTEYRHND7AY3GMDNTQPHJ22WMUMWKVBD7D746MLAN3OGVXRP" \
    --sender  "kreator"

(5) run the invoke instruction above

(6) for see the values stored:
soroban contract read --id 1 --key KSTADR
soroban contract read --id 1 --key COUNTER
soroban contract read --id 1 --key B1STAD
soroban contract read --id 1 --key MCSTAT

(7) Understanding the process
Please see the chapter https://github.com/huitemagico/kmac/wiki/KMAC-Deliverable-1

(8) More on playing with the program
Please see "user manual"
https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual


Note: see the paragraph  "About the utility shells provided".

## "About the utility shells provided":
 The following shells are basic development and test utility shell scripts.<br />
 compi.sh for compiling and test<br />
 bld.sh   for build<br />
 identities.sh 
 runk1.sh  for run<br />
 (you must edit runk1.sh with the identity of kreator obtained with identities.sh

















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


