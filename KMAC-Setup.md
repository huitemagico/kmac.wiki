# KMAC Setup
Rev. March 28, 2024 , Jun 26,2024 
## About
 This wiki page contains the steps for installing, run and test the program.
 <br>updated at >>>>jun 18 2024.
## Summary after completed steps (I) to (VI)
<pre>
cargo test
stellar contract build
deploy.sh(*)
invoke.sh(*)
</pre>

## IMPORTANT
 The official soroban setup instructions are at: https://developers.stellar.org/docs/smart-contracts/getting-started/setup
## Steps: 
The following steps have been tested in a Ubuntu 23.10

###  (I) Configuring the CLI for Testnet
 please refer to official page at https://soroban.stellar.org/docs/getting-started/setup
 cargo install --locked stellar-cli
 
(II) mkdir .soroban folder where will be stored project-specific data
 mkdir .soroban
 (must be that name)


 (III) Configuring the network configuration 
 Here I use the global option.
 (Refer to doc at https://soroban.stellar.org/docs/getting-started/setup#configuring-the-cli-for-testnet)

    stellar network add \
  --global testnet \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"

 
 (IV)  Listing the networks: <br>
  stellar network ls <br>

 
 (V) Configuring the identity that will be used to sign the transactions.
stellar keys generate --global alice --network testnet
  
 (VI) Listing the identity
  stellar keys ls <br>
  stellar keys -h  <br>
  Create and manage identities including keys and addresses<br>

  
You can see the public key of alice with:<br>

stellar keys address alice

 
  This command result in something like the following: <br>
....
GCQATL6USYMGPC4JKDHKBU644UOEHDEWZO7EH7HXPIWPDYOPCH3PGWFK


## Step 1.0 configure the identities of the KMAC2 contract:
## ------------------------------------------------------------------------------------
For this, run the following shell commands:(updated 2024 03 12)
### 

stellar keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet kreator 
\
#
soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet buyer && \
#
stellar keys address kreator <br>
stellar keys address buyer



## RESULT 
The command above must give result similar as follows: <br>
GBCJZXY5LNOXUUQI7W3VGJRWTAFFLOMFLBCGUPHU32Q6NMKJRPMURV67 <br>
GBCAEWTGRB22BOVRBRSSYLWTFSDGCIXBXI7MWY572Q6YNAEGQ77XOWM7 <br>
 (kreator id and buyer id)

## (VI) Create the project

In general, we have to "create" the project. In our case, download the project from github

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
## Step No.0: download src : git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


 Result: the directories <br>
<pre>
  (main root directory) 
      +
      |
      +-----(src directory)
                    |
                    +------------lib.rs
                    +------------test.rs
</pre>
  
## (VII) Step 3.0 run test

cargo test

## (VIII) Step 4.0 build the contract
This step generate WASM
 Build the contract

To build a Soroban contract to deploy or run, use the soroban contract build command.

stellar contract build

A .wasm file will be outputted in the target directory. 
target/wasm32-unknown-unknown/release/<name_of_the_contract>.wasm
(see the structure of the directories).<br>
The .wasm file is the built contract.

 Note: the <name_of_the_contract> is the name that appears in Cargo.toml
 [package]
 name = "<name_of_the_contract>"

 In our case: root directory: /home/alejandro/aivwork/kmac2

$ ls -al target/wasm32-unknown-unknown/release/*.wasm
#here is the wasm
-rwxrwxr-x 2 alejandro alejandro 15077 Mar 13 20:15 target/wasm32-unknown-unknown/release/kmac2.wasm

Note from Soroban page: The .wasm file contains the logic of the contract, as well as the contract [specification / interface types](https://soroban.stellar.org/docs/soroban-internals/types/fully-typed-contracts), which can be imported into other contracts who wish to call it. This is the only artifact needed to deploy the contract, share the interface with others, or integration test against the contract.

## (IX) Step 5.0 optimize build
 Not now.

## (X) Step 6.0 DEPLOY THE CONTRACT  to testnet
 Summary at this moment: I already have local env, stellar CLI, CLI configured for testnet, Configured identities.
 The deploy step generate the "Id of the contract". This ID must be copied (manually) to .soroban folder of the project root.
 To deploy our contract, run the following command:(Note: I refer this command as "deploy.sh" (Shell not provided))
<pre>
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/kmac2.wasm \
  --source alice \
  --network testnet
</pre>

This returns the ID of the contract, starting with a C. 
 In kmac2 project, returns (something like ) CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA

 Its necessary to copy that value to a file "kmac2.txt"
in the .soroban/contract-ids directory (that is necessary build by hand) under the project root:

echo "CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA" > .soroban/contract-ids/kmac2.txt


## (XI) Step 2.6  INVOKE THE CONTRACT, cold reset. (Note I refer this command as "invoke.sh" (not provided) )

 The first command of the sequence, has to be the "cold reset" message. 
 Note:for understand the sequence,  please see the [explanations here](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways)
 
Note: command review march 14, 2024

<pre>
soroban contract invoke  --id $(cat .soroban/contract-ids/kmac2.txt) \
      	--source  alice   \
	--network testnet  \
       	--   kmac    \
	--user GBCJZXY5LNOXUUQI7W3VGJRWTAFFLOMFLBCGUPHU32Q6NMKJRPMURV67  \
	--value 2    \
       	--message "cldrst"    \
       	--buyer "GBCAEWTGRB22BOVRBRSSYLWTFSDGCIXBXI7MWY572Q6YNAEGQ77XOWM7"    \
       	--sender  "kreator"
#
</pre>

 As shown above, "user" is the kreator key , buyer is the "buyer key".<br>
 The addresses of user buyer are explained above how has been obtained.<br>
 Note: the parameter sender appears to be not necessary.


## Step 2.7 INVOKE THE CONTRACT, send reset kreator adm

set the "message" ="rstkadm", same syntax as above.


## Step 2.8 INVOKE THE CONTRACT, set buyer address

set the "message" ="svb1adr", same syntax as above.
