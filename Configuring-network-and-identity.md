# How to configure network and identity.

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



 (VII) Cargo test

 (VIII)   Build
 cargo rustc --manifest-path=Cargo.toml --crate-type=cdylib --target=wasm32-unknown-unknown --profile=release-with-logs

 (IX) Inspecting the wasm generated

 ls -alt target/wa*/*logs/

  (XI) deploy
  You have to change <progname> for the program name you have set at the Cargo.toml file
  soroban contract deploy   --wasm target/wasm32-unknown-unknown/release-with-logs/<progname>.wasm    --source alice  --network testnet


  NOTE: this gives the message:
  error: Account not found  **address**

 Might need to fund account like:
  soroban config identity fund **address** --network <name>
  soroban config identity fund **address** --helper-url <url>

  NOTE: **address** is an address giving by the deploy for instance GAM65B72NBKUEOTQ7P7IFRXUCKLATBIMQG6T3OIO3T7JYCP523SPMQPO

### (XII) fund account 
 soroban config identity fund address --network testnet

### (XIII) Run deploy again
 soroban contract deploy   --wasm target/wasm32-unknown-unknown/release-with-logs/<progname>.wasm    --source alice  --network testnet
 If this command gives an ADDRESS we are OK!! :-D

### (XIV) run the program
