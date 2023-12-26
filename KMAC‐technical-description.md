# KMAC-technical description
Rev December 18, 2023
About this page: has the description of the main modules of KMAC

## The flow diagram of KMAC
Note: this is how the program is built. Dont confuse this "flow diagram" (or more specific term [Control Flow Diagram](https://en.wikipedia.org/wiki/Control_flow_diagram) ) with the [Finite State Machine](https://en.wikipedia.org/wiki/Finite-state_machine) Diagram, that **is implemented **by the program.
                                           
![kmac Data Flow Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacflowdiagram01.png)

This [data flow](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-old-data-flow-diagram) shows the main blocks of the lib.rs (main program)
## How the KMAC logic implement an Finite State Machine
The KMAC core use the matrix num as State-Event table input. How the builder user can extend the State-event table matrixnum is expplained at the [how add user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)chapter. <br>
## The KMAC architecture diagram

![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)

## Modules
After you have download the kmac from github, you has the follwing modules:<br>
lib.rs <br>
test.rs <br>
kmacusermod.rs

The kmacusermod.rs is the **only** part that the user can modify for obtain another system. You dont have to edit lib.rs for programming another application.

## Some Functions Explained

### The function11, function12,... at kmacusermod.rs

rust
<pre>

pub fn function11(env:&Env )-> String {
    let sf8 = String::from_slice(&env, "F11 DUMMY");
    return sf8;
}

pub fn function12(env:&Env )-> String {
    let sf8 = String::from_slice(&env, "F12 DUMMY");
    return sf8;
}
</pre>

These functions are to be filled by the user 'builder' according to the requirements of the user 'business' and to implement another application (different from the vending machine) with the KMAC template. See the complete process of 'how to create another application with KMAC' in a [How add user function](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#how-to-add-a-user-trx)chapter.<br>
 That's why they appear responding to a generic message. The actual action that these functions will have depends on the new application.

### savemsg
This 'savemsg' function manages a set of 'receivers' that are filled according to the nummsj.<br>
In other words, it is a handmade and rustic implementation of something similar to storing in an array,
which I haven't been able to program. :-/ <br>
The receivers are placed as is on the dashboard line.
Objective: a handmade implementation of a log or trace.
There are 7 receivers, arbitrarily.
The caller is responsible for incrementing the index.
rust
fn savemsg (env:&Env ,nummsj: usize, msg1: &mut String,msg2: &mut String, 
    msg3: &mut String, 
    msg4: &mut String, 
    msg5: &mut String, 
    msg6: &mut String, 
    msg7: &mut String, 
    strfuente: String)->usize {

    match  nummsj {
      1 => {
        *msg1=strfuente;
      }
      2 => {
        *msg2=strfuente;
      }
      3 => {
        *msg3=strfuente;
      }
      4 => {
        *msg4=strfuente;
      }
      5 => {
        *msg5=strfuente;
      }  
      6 => {
        *msg6=strfuente;
      }
      7 => {
        *msg7=strfuente;
      }
      _=> {log!(&env, "no se ???");}
    } return 0 }


### function msjtonum
This function is interesting because it shows the separation between the functions of the 'main' or 'core' and the user functions.<br>
 KMAC defines that functions 1, 2, and 3 (cldrst, rstkadm, svb1ad) are exclusive to the main and should not be manipulated in the user module. Of course, **the main program cannot be manipulated either**. <br>


rust
<pre>

fn msjtonum(msg:&String, scldrst:&String,srstkadm:&String,svb1adrms:&String, selcofblnd:&String) -> i32  {
    let mut nummsg: i32 = 9999;
    //9999 It means that the message could not be translated. It is associated with an internal message equivalent to
    // "I proceed to be able to transmit the condition without having to skip in a tremendous if :-/
    //
    if msg == scldrst      {nummsg=1;} 
    //comm cold reset segun matrix   ==1==(0,0)==(A->A)(D->A)
    if msg==srstkadm       {nummsg=2;} 
    //comm "rstkadm" 1411 aplico reset desde a -->B viene siendo == "set" ==2==(0,2)==a->b
    if msg==svb1adrms      {nummsg=9;}
    //comm set by address=>"activation of the machine"==9==(1,2)==(B-C)
    //comm if clonemsg==savekadmessage {nummsg=99;}
    //comm "savekad" 1411 off set k address on the storage ==2==(0,2)==a->b
    //comm la diferencia entre savekad y rstkadm es que savekad verifica el valor de la key anterior
    if msg==selcofblnd      {nummsg=17;}
   return nummsg;}
</pre>
### Storage management use cases
![kmac Storage management use cases](https://github.com/huitemagico/kmac/blob/main/pictures/storage01.png)

The diagram above illustrates the events related to storing an address and checking if it exists.
#### Step 1: 
Create the identities 'kreator' (the name of the admin) and 'buyer'. This CLI command returns the addresses of 'kreator' and 'buyer'. These addresses must be placed in the shell commands related to the transactions. <br>

#### Step 2: 
The admin, using the shell script cldrst.sh, reset the state of the contract. With this, the FSM flow allows the following transaction, which will store the (new) admin (kreator) address in the contract storage.

#### Step 3: 
The admin, using the shell rstkadm.sh stores the admin (kreator) address at the contract storage.

#### Step 4: 
The admin, using the shell svb1adr.sh, store the buyer address at the contract storage.

#### Step 5: 
The user "buyer", using the shell selcofb.sh send the transaction for select the coffee blend.

#### Step 6: 
The KMAC program receives the 'selcofb' transaction (select coffee blend, transaction number 17, function 7).<br>
 After verifying that the transaction is correct using the FSM model of KMAC, it checks whether the user's address (presumably the buyer) is indeed the buyer's address.<br> This is done using the 'is_init_b1add' function, first to verify its existence and then by comparing this address with the input address.<br>

### Notes about Security and require_auth
About [require_auth](https://docs.rs/soroban-sdk/20.0.0-rc2/soroban_sdk/struct.Address.html#method.require_auth) <br>
I confess that I have a lot to learn, and I couldn't use this instruction properly. <br>
As per my design (which can, of course, be not perfect and that can be (must be !) improved), the KMAC entry point is unique. Because of this, and as all transactions enter through the same entry point, the KMAC program must differentiate what to do in terms of security, depending on the command it receives.[See sequence diagram](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#vending-machine-example-sequence-diagram)<br>
 And these commands can be Admin or User (buyer) transactions . So, in the corresponding block of code, both a buyer's identity and an admin's identity would still be authorized. <br>
But I might be wrong, and the require_auth, even with my design, it could be used in some way. 

In any case, I believe that the 'Security' aspect of KMAC is well considered **in its basic form**. <br>

For example, if another address tries to send a buyer transaction, upon comparison with the stored address, it will result in an error, and the transaction will end with a 'Declined Transaction.' See examples. <br>
**NOTE: Of course, If you, as a more advanced developer in SOROBAN SDK, have a better and more efficient method for doing it, you can let me know.** The same goes for other suggestions. Thanks in advance.<br>

### [Storage management functions](https://docs.rs/soroban-sdk/20.0.0-rc2/soroban_sdk/storage/struct.Storage.html)

#### is_init_b1ad
rust
<pre>
//storage function, query if a key exist
fn is_init_b1ad(env: &Env) -> bool {
    env.storage().persistent().has(&B1STAD)
}
</pre>

Notes: 
Some useful links:<br>
[Storing Data example](https://soroban.stellar.org/docs/getting-started/storing-data) <br>
[storage struct](https://docs.rs/soroban-sdk/20.0.0-rc2.2/soroban_sdk/storage/struct.Storage.html) <br>
[soroban-sdk main page]https://docs.rs/soroban-sdk/20.0.0-rc2.2/soroban_sdk/index.html

### Soroban SDK Rust Instructions
One of the objectives of the development of KMAC is to be a 'learning element and technical discussion.' And, as I have expressed in the previous paragraph, I still have a lot to learn.<br>
This paragraph offers a vision of the KMAC program, from the instructions to the functionality. It serves as the basic starting point for a Soroban-SDK 'how-to' document.

#### match instruction
[rust match](https://doc.rust-lang.org/book/ch06-02-match.html)
In the KMAC program I have used it about twelve times. <br>
I could say that the core of an FSM implementation in KMAC is based on the ease provided by the match instruction. When the core has to decide which function to call, it uses a match instruction that includes 'all' the possible functions to call. For ease of reading, debugging, and documentation, I have separated the 'kmac-admin-core' functions (SPV=supervisor functions) from the 'user functions,' but the design of KMAC could have a large match instruction to encompass all possible functions. 
<pre>
rust
fn user_fn(env:&Env ,endstatefmsg:&i32,fnnumber:&i32, usr_ad_fn:&Address, buyer_ad:&Address)->(String, bool){
    //1,2,3 function number defined by design are "admin core". Rest of fucntions could be admin flow, or user.  
    let mut fn_msg:String;
    let mut fn_err= String::from_slice(&env, "function code but trx_proc Error! (internal)");   
    let cc:bool;
    let resbool:bool;
    match *fnnumber   {
       4=>{
        (fn_msg, cc)= kmacusermod::function4(&env);
       }
       5=>{
        (fn_msg, cc)= kmacusermod::function5(&env);
       }
       _=> {
        //internal error impossible here!
        return (fn_msg,false);
        }
    }//match
    //
    if cc==true {
       let resbool=trx_proc1 (&env, &nextstate)  ;
       if resbool==true {
        return (fn_msg,true);
       }
       else {
        return (fn_err,false);
       }
    } else {
        return (fn_msg,false);
    }
}
</pre>
