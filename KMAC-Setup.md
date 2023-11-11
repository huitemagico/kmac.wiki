# KMAC Setup
Rev. 11-11-2023
## Environment setup 
  If you want to access a comprehensive documentation for installing all the necessary tools to run the program, 
  please refer to the KMAC wiki, chapter "For installing the environment from Zero",  <br />
  at the following link: <br />
  [KMAC wiki] (https://github.com/huitemagico/kmac/wiki)

 ## Fast setup  
   The basic steps for setup and run kmac are the following: <br />

 1) cargo test <br />
 2) soroban contract build<br /> 
 3) identities setup:<br />
We need to set up some identities to use for testing and get their public keys: <br />

soroban config identity generate acc1 && \ <br />
soroban config identity generate acc2 && \ <br />
soroban config identity address acc1 && \ <br />
soroban config identity address acc2 <br />

 4) You must copy the string obtained and then insert in the runk1.sh script <br />

 Note about the shells: each kmac version (kmac1, kmac2, etc) could have updated shells for the respective kmac version.
 These are explained at the corresponding chapter at the
 KMAC wiki. Please refer to chapter title "Shells", at the kmac version.
 For example, for the kmac1 version (first deliverable)please see the chapter https://github.com/huitemagico/kmac/wiki#deliverable-1-about-the-shells<br />

soroban contract invoke \ <br />
    --source acc1 \ <br />
    --wasm target/wasm32-unknown-unknown/release-with-logs/echo2.wasm \ <br />
    --id 1 \ <br />
    -- \ <br />
    echo2\ <br />
     --user GCK3W6M5Z3W3JIHJ7M4MTKG4TH2TRMZRBFFKN3TTF6VFTFQYAN5RXPIM     \ <br />
    --value 2 \ <br />
    --message "reset" \ <br />
    --trx "ab" <br />

 5) run the run0.sh (or the runk1.sh etc. see the explanation above)

## About the shells
 The following shells are basic development and test utility shell scripts.<br />
 compi.sh for compiling<br />
 bld.sh   for build<br />
 run0.sh  for run<br />
 (you must edit run0.sh with the identities obtained in the precedent paragraph)
 (see the above paragraph "Note about the shells")
