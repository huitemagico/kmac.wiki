# KMAC User Manual
 Rev December 26, 2023 Deliverable 2&3

## About
 This page contains : 
(1) the documentation for the shells command to execute (process) and test (validate)the program "vending machine example".<br>
(2) Additionally, it describes the context of KMAC, outlining where the "Vending Machine" example fits in.
(3) The documentation of "cargo test" the program.

## Context: What is KMAC: The three views of KMAC.- 

The three views of KMAC are: The KMAC template, the KMAC Vending Machine model application example, and the extensions.

For a correct understanding of **'how to use'** KMAC, it is necessary to highlight that there are three views or contexts of the KMAC program.


### (a) The KMAC program, that provides **an template**. 


The context is the contract built with the SOROBAN library, and the intention to approach this context is a technical motivation. 
The programming of KMAC aims to be programming with design patterns, in such a way as to learn these design patterns with the SOROBAN Rust SDK library. Please see the chapter ['Design Patterns Used in KMAC.'](https://github.com/huitemagico/kmac/wiki/Design-Patterns) 
For the overview of KMAC program, please see the chapter [KMAC-technical description](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description).

### (b) The example of the Vending Machine. 
This is the Proof of Concept (POC) of the KMAC template's feature, to be able to build a  system with the model of a Finite State Machine. 
In this view, the interest lies in **how the Vending Machine model works** through the commands given to the contract and how the contract responds to these commands. 
To understand the 'sequence' of the [Vending Machine](https://github.com/huitemagico/kmac/wiki/Vending-Machine-Hardware) system, one must first **visualize the model with the FSM diagram**, (see diagram) and then input the commands and obtain the expected response.

### (c) How to extend the template.
The extensions, or how to leverage the template by 'extending' its functionality. 
This is the 
. In this view, it is necessary to understand **how to create 'new user functions'** in such a way that the 'core' of KMAC remains untouched. This way, we are leveraging the already tested code of the core, focusing on the 'business itself' of a new system. 
 Please see the details at chapter [KMAC-extending user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions).
To achieve this, KMAC provides [functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#some-functions-explained) (from 7 to 15) that can be filled by the user constructor to build a new system. This is how the example of the Vending Machine has been constructed. From an architectural point of view, there are issues to address, such as defining the context passed to each function. This context includes the current state, the proposed state, and the user working on that transaction.

**With this in consideration, the rest of the page talks about "The vending machine example"**.<br>



## The 'Business' View
### Actors and transactions
 The actors of the Vending Machine Process are:  (a) The administrator (b) the buyer.

 The administrator (sometimes referred to as Kreator in KMAC) is responsible for setting up the machine. 
 The administrator can send his "own" transactions: (see table above).
# The "vending machine" as an KMAC model application example.
##  Description of (1) what the diagram is, (2) what the application or example is, and (3) what the states and transitions are.
(1) What the diagram is : The diagram below is an [finite state machine diagram](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-finite-state-machine-model)<br>
(2) What application example: with the intention of modeling a [vending machine example](https://github.com/huitemagico/kmac/wiki/Vending-Machine-Hardware)<br>
(3) What the states and transitions are: Referring to the diagram below, the "states" are the steps through which the system (in this case, the vending machine) flows. The "transitions" are external (e.g., pressing a button) or internal (activation of a sensor) events that trigger the transition to a state. The correct system flow is modeled by the FSM, and the KMAC program ensures that this flow is correct, meaning that no transaction is processed unless permitted according to the current state of the system.<br>

## About the number of the cells, number of functions and coordinates
In the diagram below, you could see numbers like this : '1-f1' painted in RED (cell coordinate sequence-function number). And numbers like this (0,0) painted in BLUE (cell coordinate) .<br>
For the meaning of that, please refer to [KMAC how add user functions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)

![Vending Machine Example](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

## About the Setup
 The setup of the Machine involves: 
 (a) complete cold reset the machine (coldreset)
 (b) store their own address (of the admin)
 (c) store the address of the buyer.(note: the kmac only works with "one" buyer).

## The vending machine example: The sequence of command shell transactions takeaways:
### Transactions explained
### The table of transactions and states

| Actor|stage| Transaction Name |Action|Initial State| Final State|
| --- | --- |--- |--- |--- |--- |
| Admin|kmac setup  |kmac setup| [kmac setup](https://github.com/huitemagico/kmac/wiki/KMAC-Setup)|na| na |
| Admin|setup |cldrst | "Cold reset". Set the machine at A state|doesnt matter| A |
| Admin|setup |rstkadm | "Set key of admin" Set the admin address into the storage. Set the machine a "B" state|A|B|
| Admin|setup| svb1adr | "Set the buyer address" into the storage. Equivalent to "activation" the machine. Set the "C" state|B|C|
| Admin|int| retact | "Return to activ", Set C state again, after coffee delivery (internal trx*)|F|C|
| Admin|int| maint | "Maintenance" Set the machine at D state |F|D|
| Admin|int| outofs | "Out of service". Set the machine at A state |doesnt matter|A|
| Buyer|normal cycle |selcofb |Select coffee blend. The machine must be in state 'C'. The transaction is an [user function](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#user-function)- Therefore, the KMAC core [guarantees the flow defined of the FSM](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#how-the-kmac-logic-implement-an-finite-state-machine) (in this case, going to state E, from State C). Go to state E| |C|E|
| Admin|normal cycle |See the values stored.Shell command.[See the explanation at chapter below](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#read-the-values-stored-at-storage--explanation)|.  |na|na|

## The vending machine example: Version December 19, 2023 output example and explanation
This paragraph shows a run of the program, showing (a) the command (b) the output of the[dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results).
<    pre>

 cld*
[["X","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 1","Admin Function OK","A","???",
"kmacversion","NoOldMessage0","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
$ rstkadm.sh
[["A","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 2","Admin Function OK","B","???",
"kmac version","cldrst","rstkadm","nummmsg",".",".",".",".",".","."],[2,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
$ svb1adr.sh
[["B","stored B1STAD didnt existed","input user =stored KSTADR","Fn 3","Admin Function OK","C","???",
"kmac version","rstkadm","svb1adr","nummmsg",".",".",".",".",".","."],[9,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
$ selcofb.sh
[["C","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 7","SELECTED COFFEE BLEND!",
"USER Function Proc OK","kmac version","svb1adr","selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
$ buypay.sh
[["E","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 8","BUYER PAYED","USER Function Proc OK",
"kmac version","selcofblnd","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
$ retact.sh
[["F","input user <>stored B1STAD","???","input user =stored KSTADR","Fn 9","RETURN TO ACTIVE STATE",
"ADMIN FLOW Function Proc OK","kmac version","buyerpay","retactiv","numm msg",".",".",".",".",".","."],[33,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

<br>
$ cldrst.sh <---------COMMAND
[["X","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 1","Admin Function OK","A","???",
"kmac version","NoOldMessage0","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

<br>
Breaking down:
"X" => state at the time of receiving the transaction
<br>
"stored B1STAD didnt exist" => at the time of executing the command, the buyer's key was not stored
<br>
"stored KSTADR didnt exist" => at the time of executing the command, the kreator's (admin) key was not stored
<br>
"Fn 1" => the function number (see functions and transactions)
<br>
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
<br>
"A" => state in which the contract remained after applying the transaction
<br>
"kmac version" => the program version
<br>
"NoOldMessage0" => there was no previous message (transaction) in the storage
<br>
"cldrst" => the name of the transaction, which was provided in the shell command
(the rest of the values are for developer analysis)

<br>
$ rstk*
[["A","stored B1STAD didnt existed","stored KSTADR didnt existed","Fn 2","Admin Function OK","B","???","kmac version","cldrst","rstkadm","numm msg",".",".",".",".",".","."],[2,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

<br>
"A" => state at the time of receiving the transaction
<br>
"stored B1STAD didn't exist" => at the time of executing the command, the buyer's key was not stored
<br>
"stored KSTADR didn't exist" => at the time of executing the command, the kreator's (admin) key was not stored
<br>
"Fn 2" => the function number (see functions and transactions)
<br>
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
<br>
"B" => state in which the contract remained after applying the transaction
<br>
"kmac version" => the program version
<br>
"cldrst" => previous message (transaction) in the storage
<br>
"rstkadm" => the name of the transaction, which was provided in the shell command

<br>
$ svb1*
[["B","stored B1STAD didnt existed","input user =stored KSTADR","Fn 3","Admin Function OK","C","???","kmac version","rstkadm","svb1adr","numm msg",".",".",".",".",".","."],[9,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
"B" => state at the time of receiving the transaction
<br>
"stored B1STAD didn't exist" => at the time of executing the command, the buyer's key was not stored
<br>
"input user = stored KSTADR" => at the time of executing the command, it is verified that the "user" is the same data as the kreator's (admin) key stored in the storage
<br>
"Fn 3" => the function number (see functions and transactions)
<br>
"Admin Function OK" => it is recognized as an "admin" function and is correct in its KEY and FSM flow
<br>
"C" => state in which the contract remained after applying the transaction
<br>
"kmac version" => the program version
<br>
"rstkadm" => previous message (transaction) in the storage
<br>
"svb1adr" => the name of the transaction, which was provided in the shell command


<br>
$ selco*
<br>
[["C","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 7","SELECTED COFFEE BLEND!","USER Function Proc OK","kmac version","svb1adr","selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

<br>
"C" => state at the time of receiving the transaction
<br>
"input user = stored B1STAD" => before executing the transaction, the "user" is always compared with the stored buyer's key
<br>
"input user <> stored KSTADR" => before executing the transaction, the "user" is always compared with the stored KREATOR key
<br>
"Fn 7" => the function number (see functions and transactions)
<br>
"SELECTED COFFEE BLEND!" => message returned by the "user" function.
<br>
"USER Function Proc OK" => condition returned by the "user" function.
<br>
"kmac version" => the program version
<br>
"svb1adr" => previous message (transaction) in the storage
<br>
"selcofblnd" => the name of the transaction, which was provided in the shell command

<br>
$ buy*
<br>
[["E","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 8","BUYER PAYED","USER Function Proc OK","kmac version","selcofblnd","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
<br>
"E" => state at the time of receiving the transaction
<br>
"input user = stored B1STAD" => before executing the transaction, the "user" is always compared with the stored buyer's key
<br>
"input user <> stored KSTADR" => before executing the transaction, the "user" is always compared with the stored KREATOR key
<br>
"Fn 8" => the function number (see functions and transactions)
<br>
"BUYER PAYED" => message returned by the "user" function.
<br>
"USER Function Proc OK" => condition returned by the "user" function.
<br>
"kmac version" => the program version
<br>
"selcofblnd" => previous message (transaction) in the storage
<br>
"buyerpay" => the name of the transaction, which was provided in the shell command

<br>
$ buy*
<br>
[["F","input user =stored B1STAD","input user <>stored KSTADR","Trx NOT in FLOW!","Fn 8","USER Function Error","F","kmac version","buyerpay","buyerpay","numm msg",".",".",".",".",".","."],[30,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

<br>
Example of a trx that does not correspond to the flow defined by the FSM
<br>
"F" => state at the time of receiving the transaction
<br>
"input user = stored B1STAD" => before executing the trx, the "user" is always compared with the key of the buyer stored
<br>
"input user <> stored KSTADR" => before executing the trx, the "user" is always compared with the key of the KREATOR stored
<br>
"Trx NOT in FLOW!" => the core (lib.rs) internally, based on the defined function matrix, finds that the transaction does not correspond to the flow defined by the FSM
<br>
"Fn 8" => the function number (see functions and transactions)
<br>
"USER Function Error" => message delivered by the core
<br>
"F" => state at the end of the transaction process
<br>
"kmac version"
<br>
"buyerpay" => previous message (transaction) in storage
<br>
"buyerpay" => the name of the transaction, which was provided in the shell command

<    /pre>

<br>
## Vending Machine Example Sequence Diagram
This is another view of the transactions involved in the Vending Machine example.<br>
The diagram shows how the KMAC core ensures that the transactions of the buyer and admin are authorized only for these addresses.

![Vending Machine Example Sequence Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacsequencediagram.png)


<br>
**This is the end of flow of transactions and states for the Vending Machine example.**

## Cargo test the program: how to
This chapter talk about how run the [test module](https://github.com/huitemagico/kmac/wiki/test-module). <br>
Once the components of KMAC have been downloaded, and the setup procedures have been completed, you should run the test program test.rs. To do this, execute the command 'cargo test'. The sequence of messages that should appear is as follows:
NOTE: the urls pages printed have useful documentation for understand the test output, besides THIS page.
<pre>
 (1) Test transaction in correct flow: 
</pre>
Explanation: there are two main procedures: (1) "Test transaction in correct flow":It means that the provided sequence of transactions corresponds to the flow defined by the Finite State Machine (FSM) of the Vending Machine example.<br>
<pre>
(2) Test transaction in BAD sequence flow:
</pre>
 The sequence is not correct according to the flow defined by the FSM. Therefore, it is expected that the program will output the message 'Trx NOT in FLOW!', and consequently, the state of the machine does not change.
NOte: refer to [Vending Machine example](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-as-an-kmac-model-application-example)
<br>
<pre>
running 1 test
KMAC testing:
https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways
https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#the-transaction-number-vs-the-function-number
See the https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#the-transaction-number-vs-the-function-number
 (1) Test transaction in correct flow: 
--------------------------------------------------- 
user_1 from let user_1 = Address::random(&test.env);Contract(CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFCT4)
---->Testing transaction number with trx cldrst (1) 
---->Answer transaction number (1) OK.
---->Testing Final state after trx cldrst:
...after Message cldrst==1 ...final state=A: OK
Testing Message cldrst==1 successfully.

---->Testing transaction number with trx rstkadm (2) 
---->Answer transaction number (2) OK.
---->Testing Final state after trx rstkadm:
...after Message rstkadm...final state=B: OK

---->Testing transaction number with trx svb1adr (9)  
---->Answer transaction number (9) OK.
---->Testing transaction number with trx selcofblnd (17)   
---->Answer transaction number (17) OK.
---->Testing transaction number with trx buyerpay (fn8-transaction 30)
---->Answer transaction number (30) OK.
---->Testing transaction number with trx retactiv (fn9-transaction 33)
---->Answer transaction number (33) OK.
function7out (String(), true)
function15out (String(), true)
Writing test snapshot file for test "test::test_main" to "test_snapshots/test/test_main.1.json".
 (1) Test transaction in correct flow: END
------------------------------------------------------- 
 (2) Test transaction in BAD sequence flow:
------------------------------------------------------- 
---->Testing transaction number with trx cldrst (1) 
---->Answer transaction number (1) OK.
---->Testing Final state after trx cldrst:
...after Message cldrst==1 ...final state=A: OK
...after Message buyerpay...not change the state...A...cldrst==1 ...final state=A: OK
---->Testing transaction NOT IN FLOW (buyerpay)
---->Testing transaction NOT IN FLOW (buyerpay) OK) 
Writing test snapshot file for test "test::test_main" to "test_snapshots/test/test_main.2.json".
 (2) Test transaction in BAD sequence flow: END
------------------------------------------------------- 
test test::test_main ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.09s

</pre>

## about transaction number,transaction name,final state, auth_flag
This chapter is an takeaways or summary about these "parameters" specially concerned to test program.
<br>
std::println!("---->Testing the (transaction number)=F(transaction name) AND the (final state)=F(transaction, user)");
<br>
(a) the transaction number is the result of the transaction name "function".
<br>
(b) Final state
Final state= Function (transaction, user, correct sequence)
<br>
(c) the "auth_flag"
I have used the [require_auth](https://soroban.stellar.org/docs/basic-tutorials/auth) method and I have decided to skip off or not this method. This is the work of "auth_flag" (third parameter). 
<br>Why? The reason is checking the custom way of evaluate if the calling user has the authorization for call the contract.
If the number ==5 then the program use 


## About Initialize the cycle, but with the contract already initialized.
"The cycle":  what it means. It refers to the ['Vending Machine cycle'](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways) which has two parts: the [admin-spv](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#types-of-functions) cycle and the 'user' cycle, which in turn has 'user' transactions and 'admin-flow' transactions.
<br>
Note: The KMAC core manage the Admin-Cycle, that, in the case of vending machine example, ends in "B" state. Then there is the svb1addr trx that is of "Admin-Flow". In this case, the svb1addr belong to "user cycle".
<br>
Now, with this, when the contract is initialized (for a 'unique time' in the life of the contract), this differs from the 'Vending Machine cycle,' which, eventually, includes a 'cold reset.'.
<br>
The dashboard output is different in one or another case. This is the reason because the final state appears in (6th) or (5th) place at the dashboard. See Issues and improvements.