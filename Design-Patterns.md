# KMAC Project

![Visitas](https://komarev.com/ghpvc/?username=huitemagico&repo=kmac&color=blue)

# Design Patterns
## What are design patterns and what is the approach to them from the KMAC program?
This was an ambitious proposal! I will try to explain the objectives, whether these objectives were achieved, and what problems were encountered.

I must make it clear that these notes are just comments, although based on common practices and my own experience. In no way am I suggesting that 'this is how things should be done.' This observation is especially true from my perspective as a novice in both the [Rust language](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90technical-description#soroban-sdk-rust-instructions), the SOROBAN library, and the smart contracts business. <br>
That being said, I believe that the patterns outlined below are useful and often necessary for the development, production deployment, and successful utilization (or sale) of a system.

### Design: The "template" approach
I would like to emphasize that the KMAC project is a 'State Machine Template.' 
Now, what does the term 'template' mean?

"A software template in programming refers to a pre-designed structure or framework that serves as a starting point for creating software applications. It provides a blueprint or skeleton that developers can use to build upon and customize according to their specific requirements. <br>
Software templates often include common functionalities, design patterns, and code snippets that can be reused across multiple projects, saving time and effort.<br> They help streamline the development process by providing a standardized structure and reducing the need to write repetitive code from scratch."

 **How has the design varied throughout the stages of development?** The design has not changed in its fundamental aspect, which is to provide the community with an educational discussion element and to leverage reusable elements. 

 The ultimate goal is to have a tool that allows for faster program generation and facilitates the process of development, implementation, testing, and user review in a 'spiral of successive refinements.' 

 Please refer to the document 'Original Architecture,' specifically the diagram 'Development in Iterative and Successive Refinements.[KMAC original architecture idea](https://github.com/huitemagico/kmac/blob/main/kmac_techArchDoc.pdf)|

### Design and coding: Declarative coding
Declarative coding involves adding new flows for a new model and functions to the matrix. It's a 'kind of' [declarative coding](https://en.wikipedia.org/wiki/Declarative_programming). This is because the 'builder-user' doesn't have to worry about the flow of the cycle; he/she only needs to fill in numbers and names in the matrix.

Obviously, the builder-user has to program specific business actions, such as filling a database, for instance.

### Design and coding: separating components
KMAC programming attempts to follow Structured Programming-Procedural style.<br>
Theory on this [techtarget](https://www.techtarget.com/searchsoftwarequality/definition/structured-programming-modular-programming) and [wikipedia](https://en.wikipedia.org/wiki/Structured_programming).<br>
 In this approach, there is a significant and fundamental structure, namely the separation between the 'core' and the 'user module'. <br>
This is aimed at enhancing clarity, provability, and follows the design principle of providing a module for 'user programming', while leaving the 'core' as a sort of library. <br>
Note: In future versions, KMAC is expected to evolve into providing a library crate.


### Design: The finite state machine model.
The entire KMAC program is based on the model of the [Finite State Machine](https://en.wikipedia.org/wiki/Finite-state_machine).
![Vending Machine Example](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

The diagram above 'Vending Machine Example' shows the model for the application built with KMAC.


The way KMAC has been conceived, and one of the objectives outlined in the proposal, is to work intensively with this model to generate smart contracts. **The entire KMAC system serves as a Proof of Concept (POC) of its usage**.<br>
The Finite State Machine model is useful for define a FLOW of a procedure, and easily add functions and validate the correctness of accepting one transaction depending on the "state" of the Machine. <br>
The way as KMAC help to "generate" (another) smart contract, could be understand seeing the architectural design chapter on the "extension functions", and the "[matrix of transactions](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions)" to see how the KMAC has been built and how implement one FSM.<br>

Furthermore, please see the ["Three views of KMAC"](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-three-views-of-kmac-)

#### The advantages of FSM 
 (a) a clear and precise graphical way to design and build systems with multiple inputs and processes. <br>
 (b) an effective way to facilitate program testing and quality control: When the 'machine' is in a certain state, the valid alternatives of allowed transactions are clear. <br>
 (c) An easy progression of program development and testing. As you advance in the states of the model, you add the code that handles it. 
 In this regard, the good news of using the KMAC template would be the ability to focus on specific 'business functions' without worrying about the implementation of the FSM, as the KMAC core takes care of that.<br>

### Design: the old Data Flow Diagram.
The main program (core) of KMAC is divided into several steps or stages. <br>
These steps are structured into various functions. <br> Nonetheless, a very good way to design and document, "graphical", is through a flowchart. (Note: An interesting history of this tool can be found at https://en.wikipedia.org/wiki/Flowchart, and it's also worth checking https://www.lucidchart.com/pages/data-flow-diagram. ) <br>
Regarding the drawing tool, there are several options; I use Visual Paradigm.  <br>
See the following diagram.

 ![kmac Data Flow Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacflowdiagram01.png)

### Coding: logging
I think that logs or traces are always useful. The official Rust logging component cannot be used (https://docs.rs/log/latest/log/). 

The Soroban SDK provides a [logging system](https://soroban.stellar.org/docs/basic-tutorials/logging), which can be used in test mode. 

Additionally, we can use the [event publication](https://soroban.stellar.org/docs/basic-tutorials/events) component for testing and debugging purposes. 
Event reading is a topic that is not worked on in KMAC.
However, events can be directed to a debug analysis file. 

In the KMAC program, "event publishing" is used when the program is set in open trace mode.

#### Example events publishing
<pre>
cldrst.sh   2>> debuganalys.txt 1>> debuganalys.txt
cat debug*
2023-12-07T17:21:04.996765Z  INFO soroban_cli::log::diagnostic_event: 0: DiagnosticEvent {
    in_successful_contract_call: true,
    event: ContractEvent {
        ext: V0,
        contract_id: Some(
            Hash(478ae81be0db93364cf911087990e3eb8be3889f229e70a2e261bd38e3cd4afb),
        ),
        type_: Contract,
        body: V0(
            ContractEventV0 {
                topics: VecM(
                    [
                        Symbol(
                            ScSymbol(
                                StringM(COUNTER),
                            ),
                        ),
                        Symbol(
                            ScSymbol(
                                StringM(increment),
                            ),
                        ),
                    ],
                ),
                data: U32(
                    5,
                ),
            },
        ),
    },
}
[["A","Fn 1","A","???","???","???","???","kmac v2.0 =stage 2-deliverable2='trial run' December 04-2023-2106","cldrst","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
2023-12-07T17:21:35.382994Z  INFO soroban_cli::log::diagnostic_event: 0: DiagnosticEvent {
    in_successful_contract_call: true,
    event: ContractEvent {
        ext: V0,
        contract_id: Some(
            Hash(478ae81be0db93364cf911087990e3eb8be3889f229e70a2e261bd38e3cd4afb),
        ),
        type_: Contract,
        body: V0(
            ContractEventV0 {
                topics: VecM(
                    [
                        Symbol(
                            ScSymbol(
                                StringM(COUNTER),
                            ),
                        ),
                        Symbol(
                            ScSymbol(
                                StringM(increment),
                            ),
                        ),
                    ],
                ),
                data: U32(
                    6,
                ),
            },
        ),
    },
}
[["A","Fn 1","A","???","???","???","???","kmac v2.0 =stage 2-deliverable2='trial run' December 04-2023-2106","cldrst","cldrst","numm msg",".",".",".",".",".","."],[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]

</pre>

### Coding: the KMAC Dashboard: utility for inspecting results
Why is this in the 'Design Pattern' chapter? Because I'm convinced that **there should always be a way** to monitor the running output.<br>
 As logs and events **are sometimes difficult and cumbersome to use**, the KMAC dashboard proves useful for viewing the results.

#### The dashboard output
Note: take a look at the run [trial explained dashboard output](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation).
<pre>
$ cldrst*
[["X","stored B1STAD didnt existed","Fn 1","A","???","???","???",
"kmac v2.0 =stage 2-deliverable2='trial run' December 07-2023-1904",
"NoOldMessage0","cldrst","numm msg",".",".",".",".",".","."],
[1,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
</pre>

<br>

#### The dashboard fields

"X" : state before transaction<br>
"stored B1STAD didnt existed": related to stored B1 address, before the transaction<br>
"Fn 1": function triggered by the transaction<br>
"A": state after the transaction<br>
"kmac v2.0 =stage 2-deliverable2='trial run'": version of the program<br>
"NoOldMessage0": stored message , before the trx<br>
"cldrst" : the received message  (translated internally to Fn1 in this case)<br>

Other fields are for developer log.


### Designing & Coding & Documenting: The eternal pseudo code
The pseudo code or pseudo language it's trendy. Lets see some articles:

    [Techxplore](https://techxplore.com/news/2023-06-language-scalable-self-learners.html)
    [Kinsta](https://kinsta.com/knowledgebase/what-is-pseudocode/)
    [Coding Ninjas](https://www.codingninjas.com/studio/library/pseudocodes-in-software-engineering)
    [Coding Ninjas](https://www.codingninjas.com/studio/library/pseudocodes-in-software-engineering)
    [TUDelft](https://pure.tudelft.nl/ws/portalfiles/portal/66539865/pseudocode.pdf)

The tool is not new, indeed. [Donald C. Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) in his ["The Art of Computer Programming"](https://doc.lagout.org/science/0_Computer%20Science/2_Algorithms/The%20Art%20of%20Computer%20Programming%20(vol.%201_%20Fundamental%20Algorithms)%20(3rd%20ed.)%20%5BKnuth%201997-07-17%5D.pdf) decided to use a mythical computer with his also mythical language, the 'MIX'. Anecdotal and historical. :-D

#### KMAC and pseudo language
The advantages of using pseudocode are:

    Easier to write than drawing flow charts, for instance.
    Facilitates logical clarity.
    Simplifies the communication of logic to others.

As [a study](https://pure.tudelft.nl/ws/portalfiles/portal/66539865/pseudocode.pdf) suggests, 'What is the goal of pseudocode? Pseudocode is a clear, compact, unambiguous description of an algorithm or computer program aimed at communicating this to other people.'

I have used pseudocode to explain the approach used by KMAC in the 'Allow List implementation.'

### Allow list logic and implementation
Note: I must declare that this is not a complete implementation because KMAC uses only one buyer. I hope in future projects I can develop a more comprehensive implementation.<br>

Kmac receive the following parameters related to this: Current_Address_executor, Nominal_Buyer_Address, Transaction_Message

<pre>
If  Transaction_Message is cold_reset 
then
  //trust that this transaction is unique in the cycle life of the contract
  //trust that the Current_Address_executor IS the administrator
  //Then, store the Current_Address_executor AS the administrator Key
  Store_at_Persistent_Storage (Current_Address_executor, KEYOFADMIN)
end if

If  Transaction_Message is Store_Buyer_Address 
then
  //trust that this transaction is unique in the cycle life of the contract
  //trust that the Current_Address_executor IS the administrator
  //Then, store the Current_Address_executor AS the administrator Key
  If Verify_Stored_Key_Admin != Current_Address_executor
  then
      Declined_Transaction;
  else 
     Store_at_Persistent_Storage (Nominal_Buyer_Address, KEYOFBUYER)
end if

If Transaction_Message belong_to_buyer_transactions
then
  If Not_exist_Stored_Key_buyer
  then
     Declined_Transaction;
  end if;
  If Verify_stored_key_buyer != Current_Address_executor
  then 
     Declined_Transaction;
  else
     Process_Buyer_Transaction;
  end if;
end If;
</pre>



