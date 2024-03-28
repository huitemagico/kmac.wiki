# KMAC Setup
Rev. March 28, 2024 <--in review
## About
 This wiki page contains the steps for installing, run and test the program.
 This wiki page contains updated at >>>> march 28, 2024.

## IMPORTANT
 The official soroban setup instructions are at: https://soroban.stellar.org/docs/getting-started/setup
## Steps: 
The following steps have been tested in a Ubuntu 23.10

###  (I) Configuring the CLI for Testnet
 please refer to official page at
 https://soroban.stellar.org/docs/getting-started/setup

 (II) mkdir .soroban folder where will be stored project-specific data
 mkdir .soroban
 (must be that name)


 (III) Configuring the network configuration 
 Here I use the global option.
 (Refer to doc at https://soroban.stellar.org/docs/getting-started/setup#configuring-the-cli-for-testnet)

  soroban config network add --global testnet \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"

 
 (IV)  Listing the networks: <br>
   soroban config network ls <br>

   Important Note: here I dont know HOW specify listing only "project-specific" or "global" networks.
   I see that with this command are listing  "project-specific" AND global networks.
   Having said that, the result of the command ("soroban config network ls"), must be "testnet". 

   The global networks are stored at main user folder.
 

 (V) Configuring the identity that will be used to sign the transactions.
   This identity will be "global" identity: will be stored at folder 
   
   Refer to https://soroban.stellar.org/docs/getting-started/setup#configure-an-identity

   NOTE: updated 2024/03/12 the following: <br>

   soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network  testnet alice

   (obsolete this:)   soroban config identity generate --global alice

  
 (VI) Listing the identity

  soroban config identity ls <br>

  Important note: I see that with this command are listing "project-specific" AND global identity. 
   The global identity are stored at main user folder.
  Having said that, the result is "alice
test" (Note 2024/03/12: it seems that "test" identity is automatically generated?)
<br>
  To see the public key of alice: <br>

soroban config identity address alice

  soroban keys address alice<br> ??? obsolete???
  This command result in something like the following: <br>
GDRFKWNAM5LKP7IVDWEMDDUKPOKQJIK624KXYX4UL7OSDVXVRBKEOEWF

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


## Step 1.0 configure the identities of the KMAC2 contract:
## ------------------------------------------------------------------------------------
For this, run the following shell commands:(updated 2024 03 12)
### 
soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet kreator && \
#
soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet buyer && \
#
soroban config identity address kreator && \
soroban config identity address buyer


## RESULT 
The command above must give result similar as follows: <br>
GBCJZXY5LNOXUUQI7W3VGJRWTAFFLOMFLBCGUPHU32Q6NMKJRPMURV67 <br>
GBCAEWTGRB22BOVRBRSSYLWTFSDGCIXBXI7MWY572Q6YNAEGQ77XOWM7 <br>
 (kreator id and buyer id)

## Step 2.0 Create the project

In general, we have to "create" the project. In our case, download the project from github

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
## Step No.0: download src : git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


 Result: the directories 
  (main root directory) 
      +------------------+
                         |
                         +-----(src directory)
                                   |
                                   +------------lib.rs
                                   +------------test.rs
  
## Step 3.0 run test

cargo test

## Step 4.0 build the contract
This step generate WASM
 Build the contract

To build a Soroban contract to deploy or run, use the soroban contract build command.

soroban contract build

A .wasm file will be outputted in the target directory. The .wasm file is the built contract.

target/wasm32-unknown-unknown/release/<name_of_the_contract>.wasm
 Note: the <name_of_the_contract> is the name that appears in Cargo.toml
 [package]
 name = "<name_of_the_contract>"

 In our case: root directory: /home/alejandro/aivwork/kmac2

$ ls -al target/wasm32-unknown-unknown/release/*.wasm
#here is the wasm
-rwxrwxr-x 2 alejandro alejandro 15077 Mar 13 20:15 target/wasm32-unknown-unknown/release/kmac2.wasm

Note from Soroban page: The .wasm file contains the logic of the contract, as well as the contract [specification / interface types](https://soroban.stellar.org/docs/soroban-internals/types/fully-typed-contracts), which can be imported into other contracts who wish to call it. This is the only artifact needed to deploy the contract, share the interface with others, or integration test against the contract.

## Step 5.0 optimize build
 Not now.

## Step 6.0 DEPLOY THE CONTRACT  to testnet
 Summary at this moment: I already have local env, soroban CLI, CLI configured for testnet, Configured identities.
 The deploy step generate the "Id of the contract". This ID must be copied (manually) to .soroban folder of the project root.
 To deploy our contract, run the following command:

soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/kmac2.wasm \
  --source alice \
  --network testnet

This returns the ID of the contract, starting with a C. 
 In kmac2 project, returns (something like ) CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA

 Its necessary to copy that value to a file "kmac2.txt"
in the .soroban/contract-ids directory under the project root:

echo "CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA" > .soroban/contract-ids/kmac2.txt


## Step 2.6  INVOKE THE CONTRACT, cold reset

 The first command of the sequence, has to be the "cold reset" message. 
 Note:for understand the sequence,  please see the [explanations here](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways)
 
Note: command review march 14, 2024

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
 As shown above, "user" is the kreator key , buyer is the "buyer key". Note: the parameter sender appears to be not necessary.


## Step 2.7 INVOKE THE CONTRACT, send reset kreator adm

set the "message" ="rstkadm", same sintax as above.


## Step 2.8 INVOKE THE CONTRACT, set buyer address

set the "message" ="svb1adr", same sintax as above.
