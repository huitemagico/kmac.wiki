README.md of holita*
Rev December 09, 2023 17:14

**NOTE:** This is an error that occurs to me and another member of the Soroban community, as of December 09, 2023. 
 It's possible that by future dates, this may have been resolved, either because I discover 'my' error or because the problem indeed existed and was resolved by Soroban engineers. I must make it clear that it could be an error on my part.

 https://github.com/huitemagico/kmac/tree/main/contracts/holita4

## This folder contains an zip file of a working "hello world" contract.


## What is inside the folder:
This is a test attempting to work around a problem I am facing in deploying a contract.

See https://discord.com/channels/897514728459468821/1182199504024375296

![deploy error december 03. 2023](https://github.com/huitemagico/kmac/blob/main/pictures/deployerror.png)

## What means that problem.
I don't know what the origin of the problem is. Refer to the Discord conversation above.

If you have encountered the error described in the Discord conversation while attempting to deploy a contract, you can try the following steps:
0. Configure your identity and network (it is better to use the 'global' option). For instructions, please visit https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity."

 **Now download the zip and generate an running test program:**

1. download gzip
2. move zipped to an test folder, for instance $HOME/hola
2. unzipped the file ---> gunzip holita4.gz
3. extract the content ---> tar xvf holita
4. (now you could delete the .gz file)
5. Standing on $HOME/hola, run the test  ---->cargo test
6. build  ---> soroban contract build --profile release-with-logs
7. deploy -->
soroban contract deploy   --wasm target/wasm32-unknown-unknown/release-with-logs/holita.wasm    --source alice   --network testnet


If the deploy is ok, then you can follow the steps indicated at [wiki page](https://github.com/huitemagico/kmac/wiki/Configuring-network-and-identity) for storing the address.

Run the contract:

 soroban contract invoke \
  --id $(cat .soroban/holita-id) \
  --source alice \
  --network testnet \
  -- \
  hello \
  --to RPC \


  If running is ok, then you have an development environment.
  For that you could  cp -r to another folder and replace it for your
  lib.rs and test.rs
  

This is a test. Use it at your own risk. Before using this, make sure to back up your files.
The official Soroban page is: https://soroban.stellar.org/docs/
