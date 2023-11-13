# KMAC Setup
Rev. 11-11-2023
## About
This page contains the steps for installing, run and test the program.
The shell scripts should be updated to the current version.

## Environment setup 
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

