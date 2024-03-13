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

## Step 1.
 Please follow the instructions [for configure network and identity](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity)

## Step 2.
##------------------------------------------------------------------------------------
2.1. configure the identities of the KMAC2 contract:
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
 Result: the directories as above image.
## Step 2.2. run test
 cargo test

## Step 2.3 build the contract
 Generate WASM

## Step 2.4 opt. build

## Step 2.5. deploy to testnet
 I have local env, soroban CLI, configure CLI for testnet, Config identities
 deploy. Genera Id of the contract. The ID is copied to .soroban folder of the project root

## Step 2.6 
Step 3 DEPLOY THE CONTRACT
Deploy

To deploy your HelloWorld contract, run the following command:

soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/soroban_hello_world_contract.wasm \
  --source alice \
  --network testnet

This returns the ID of the contract, starting with a C. Let's put it somewhere semi-permanent so we can use it later. Copy that value and put it into a file in the .soroban/contract-ids directory called soroban_hello_world_contract.txt.

echo "C...[your contract id here]" > .soroban/contract-ids/soroban_hello_world_contract.txt


Step 4: 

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


