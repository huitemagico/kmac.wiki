# KMAC Setup
Rev. Nov 26-2023
## About
This page contains the steps for installing, run and test the program, corresponding to the "Stage-1" ("Deliverable-1") version.

## IMPORTANT!!
The setup use soroban version: 
 Please refer to official soroban setup instructions: https://soroban.stellar.org/docs/getting-started/setup
 The RUSTC version should be rustc 1.72 or newer.

## (2) git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation

```
Th following steps have been tested in a Mac OS Monterey 12.5.1, and Ubuntu 22.4
The main page is at Soroban site:
There 12 steps at all.
1. Install Rust 1.74.0
2. Install Target
3. Soroban CLI
4. Configure net. In my case I will use local net named AIVNET, so the command is:
soroban config network add AIVNET  \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"

5. Identity for alice
6. Friendbot for alice (optional?)
7. edit Cargo.toml
8. cargo test
cargo test -- --nocapture
9. build
soroban contract build --profile release-with-logs
10. deploy
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release-with-logs/kmac2.wasm \
  --source alice \
  --network  AIVNET
11. Insert the address obtained in step above in echo command:
echo "CBMSXFIJXJXUTY3AX74ZH2SPA7LWATOI3HRTEXW6A3BOW6CYCWY26M2C" >.soroban/kmac2-id
12. configure the identities of the KMAC2 contract:
For this, run the following shell commands:
```bash
soroban config identity generate kreator && \

soroban config identity generate buyer && \

soroban config identity address kreator && \

soroban config identity address buyer
``
13. cold reset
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

14. reset kreator adm

soroban contract invoke   --id $(cat .soroban/kmac2-id) \
      	--source  alice   \
	--network AIVNET  \
       	--   kmac    \
	--user "GC7Z767SQ3YKCF5R4BUEQ5WGQEA76R36XXCH6STEI3Y6BBDW33NSF6WC"         \
	--value 2    \
       	--message "rstkadm"    \
       	--buyer "GBPNR4J7F2SFCPKQANTTSYJOT43ZVHI6DSHVKHZFEOUJXVIDWUMHWZUE"    \
       	--sender  "kreator"

15. set buyer address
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



# KMAC Setup
Rev. Nov 26-2023
## About
This page contains the steps for installing, run and test the program, corresponding to the "Stage-1" ("Deliverable-1") version.

## IMPORTANT!!
The setup use soroban version: 
 Please refer to official soroban setup instructions: https://soroban.stellar.org/docs/getting-started/setup
 The RUSTC version should be rustc 1.72 or newer.

## (2) git clone from github 
Last version of program at
https://github.com/huitemagico/kmac
See the doc at https://github.com/huitemagico/kmac/wiki/KMAC-Stage-2-%E2%80%90-Deliverable-2-Documentation

```
Th following steps have been tested in a Mac OS Monterey 12.5.1, and Ubuntu 22.4
The main page is at Soroban site:
There 12 steps at all.
1. Install Rust 1.74.0
2. Install Target
3. Soroban CLI
4. Configure net. In my case I will use local net named AIVNET, so the command is:
soroban config network add AIVNET  \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"

5. Identity for alice
6. Friendbot for alice (optional?)
7. edit Cargo.toml
8. cargo test
cargo test -- --nocapture
9. build
soroban contract build --profile release-with-logs
10. deploy
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release-with-logs/kmac2.wasm \
  --source alice \
  --network  AIVNET
11. Insert the address obtained in step above in echo command:
echo "CBMSXFIJXJXUTY3AX74ZH2SPA7LWATOI3HRTEXW6A3BOW6CYCWY26M2C" >.soroban/kmac2-id
12. configure the identities of the KMAC2 contract:
For this, run the following shell commands:
```bash
soroban config identity generate kreator && \

soroban config identity generate buyer && \

soroban config identity address kreator && \

soroban config identity address buyer
``
13. cold reset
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

14. reset kreator adm

soroban contract invoke   --id $(cat .soroban/kmac2-id) \
      	--source  alice   \
	--network AIVNET  \
       	--   kmac    \
	--user "GC7Z767SQ3YKCF5R4BUEQ5WGQEA76R36XXCH6STEI3Y6BBDW33NSF6WC"         \
	--value 2    \
       	--message "rstkadm"    \
       	--buyer "GBPNR4J7F2SFCPKQANTTSYJOT43ZVHI6DSHVKHZFEOUJXVIDWUMHWZUE"    \
       	--sender  "kreator"

15. set buyer address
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

