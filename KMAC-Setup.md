# KMAC Setup
Rev. March 12, 2024
## About
 This wiki page contains the steps for installing, run and test the program.
 This wiki page contains updated at march 12, 2024.

## IMPORTANT
 Please refer to official soroban setup instructions: https://soroban.stellar.org/docs/getting-started/setup
 That page contains UPDATED instructions.

 

## git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation

## steps

The following steps have been tested in a Mac OS Monterey 12.5.1, and Ubuntu 22.4

## Step 1.
 Please follow the instructions [for configure network and identity](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity)
## Step 2.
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
The command above must give result as follows: <br>
GBCJZXY5LNOXUUQI7W3VGJRWTAFFLOMFLBCGUPHU32Q6NMKJRPMURV67 <br>
GBCAEWTGRB22BOVRBRSSYLWTFSDGCIXBXI7MWY572Q6YNAEGQ77XOWM7 <br>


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


