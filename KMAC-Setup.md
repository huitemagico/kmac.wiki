# KMAC Setup
Rev. March 13, 2024 <--in review
## About
 This wiki page contains the steps for installing, run and test the program.
 This wiki page contains updated at >>>> march 13, 2024.

## IMPORTANT
 The official soroban setup instructions are at: https://soroban.stellar.org/docs/getting-started/setup
 
The following steps have been tested in a Mac OS Monterey 12.5.1, and Ubuntu 22.4 
## Step No.0: download src : git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation


obsolete [for configure network and identity](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity)

## Step 2.0

2.1. configure the identities of the KMAC2 contract:
##------------------------------------------------------------------------------------
For this, run the following shell commands:
```bash
###updated 2024 03 12
### see https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity
### 
soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet kreator && \
#
soroban keys generate --global --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015" --network testnet buyer && \
#
soroban config identity address kreator && \
soroban config identity address buyer

`` 
The command above must give result similar as follows: <br>
GBCJZXY5LNOXUUQI7W3VGJRWTAFFLOMFLBCGUPHU32Q6NMKJRPMURV67 <br>
GBCAEWTGRB22BOVRBRSSYLWTFSDGCIXBXI7MWY572Q6YNAEGQ77XOWM7 <br>

## Step 2.1 Create the project
 In our case, download the project from github

 Result: the directories 
  (main project) 
      +------------------(src directory)
  
## Step 2.2. run test
 cargo test

## Step 2.3 build the contract
 ---> Generate WASM
 Build the contract

To build a Soroban contract to deploy or run, use the soroban contract build command.

soroban contract build


A .wasm file will be outputted in the target directory. The .wasm file is the built contract.

target/wasm32-unknown-unknown/release/<name_of_the_contract>.wasm
 Note: the <name_of_the_contract> is the name that appears in Cargo.toml
 [package]
 name = "<name_of_the_contract>"

 In our case: kmac2.wasm
$ ls -al target/wasm32-unknown-unknown/release
total 48
drwxrwxr-x  7 alejandro alejandro  4096 Mar 13 20:15 .
drwxrwxr-x  3 alejandro alejandro  4096 Mar 13 20:14 ..
drwxrwxr-x  5 alejandro alejandro  4096 Mar 13 20:14 build
-rw-rw-r--  1 alejandro alejandro     0 Mar 13 20:14 .cargo-lock
drwxrwxr-x  2 alejandro alejandro  4096 Mar 13 20:15 deps
drwxrwxr-x  2 alejandro alejandro  4096 Mar 13 20:14 examples
drwxrwxr-x 14 alejandro alejandro  4096 Mar 13 20:14 .fingerprint
drwxrwxr-x  2 alejandro alejandro  4096 Mar 13 20:14 incremental
-rw-rw-r--  1 alejandro alejandro   212 Mar 13 20:15 kmac2.d
-rwxrwxr-x  2 alejandro alejandro 15077 Mar 13 20:15 kmac2.wasm


The .wasm file contains the logic of the contract, as well as the contract's [specification / interface types](https://soroban.stellar.org/docs/soroban-internals/types/fully-typed-contracts), which can be imported into other contracts who wish to call it. This is the only artifact needed to deploy the contract, share the interface with others, or integration test against the contract.

## Step 2.4 opt. build
 Not now.

## Step 2.5. DEPLOY THE CONTRACT  to testnet
 I have local env, soroban CLI, configure CLI for testnet, Config identities
 deploy. Genera Id of the contract. The ID is copied to .soroban folder of the project root


To deploy our contract, run the following command:

soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/kmac2.wasm \
  --source alice \
  --network testnet

This returns the ID of the contract, starting with a C. 
 In kmac2 project, returns CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA

 Its necessary to copy that value to a file "kmac2.txt"
in the .soroban/contract-ids directory under the project root:

echo "CAFHPPK4DEFMDBMO4RVFVFMTGE65IZ7UIERATEG7TOG4BFHYZ5LD3WWA" > .soroban/contract-ids/kmac2.txt


Step 4: 
 INVOKE THE CONTRACT

soroban contract invoke \
  --id $(cat .soroban/contract-ids/soroban_hello_world_contract.txt) \
  --source alice \
  --network testnet \
  -- \
  hello \
  --to RPC

2.2. send cold reset message
soroban contract invoke   --id $(cat .soroban/kmac2-id) \
      	--source  alice   \
	--network AIVNET  \
       	-- \
        kmac    \
	--user  "GC7Z767SQ3YKCF5R4BUEQ5WGQEA76R36XXCH6STEI3Y6BBDW33NSF6WC" \
	--value 2    \
       	--message "cldrst"    \
       	--buyer "GBPNR4J7F2SFCPKQANTTSYJOT43ZVHI6DSHVKHZFEOUJXVIDWUMHWZUE" \
       	--sender  "kreator"

2.3. send reset kreator adm

soroban contract invoke   --id $(cat .soroban/kmac2-id) \
      	--source  alice   \
	--network AIVNET  \
       	--   kmac    \
	--user "GC7Z767SQ3YKCF5R4BUEQ5WGQEA76R36XXCH6STEI3Y6BBDW33NSF6WC"         \
	--value 2    \
       	--message "rstkadm"    \
       	--buyer "GBPNR4J7F2SFCPKQANTTSYJOT43ZVHI6DSHVKHZFEOUJXVIDWUMHWZUE"    \
       	--sender  "kreator"

2.4. set buyer address
soroban contract invoke   --id $(cat .soroban/kmac2-id) \
      	--source  alice   \
	--network AIVNET  \
       	-- \
        kmac    \
	--user  "GC7Z767SQ3YKCF5R4BUEQ5WGQEA76R36XXCH6STEI3Y6BBDW33NSF6WC" \
	--value 2    \
       	--message "svb1adr"    \
       	--buyer "GBPNR4J7F2SFCPKQANTTSYJOT43ZVHI6DSHVKHZFEOUJXVIDWUMHWZUE" \
       	--sender  "kreator"


