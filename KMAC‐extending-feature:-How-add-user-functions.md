# The complete FSM Diagram of the Vending Machine
![VMP transactions](https://github.com/huitemagico/kmac/blob/main/pictures/kmcorefsmdiagram10.vpd.png)

# HOW TO ADD A USER TRX 
KMAC is an "template" that you can use for modelling and developing another FSM based system.
That means that KMAC has an "Extending features".
Details on that at [KMAC template](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#what-is-kmac-the-three-views-of-kmac-)

For implementing this "extending feature", KMAC program use 2 matrix for representing the states, transactions, transitions and functions.
This page explain how you can edit these matrix for program another system

## 0. Understand the “matrix”.
Transaction & Function Matrix" (matrixnum + corefunc)
Note: There are TWO matrices: matrixnum (trx) and corefunc (functions)

## M A T R I X N U M
### The matrixnum is defined in lib.rs
The matrixnum is defined and initialized in the main program block

(step1) 'MATRIXNUM fill the matrix with consecutive numbers' <br>

<br> Important: **Users do not need to and MUST NOT edit the main program lib.rs**. <br>
"Editing" (really not directly!) the matrix is done in the 'user module'."matrixnum <br>

(step 2) put 99999 WHERE NO EXISTS trx

### How it works: 
In the main module, transactions are _**interpreted**_ as follows, using matrixnum:
Note: The configuration of matrixnum is done in the kmacusermod user module, function put_coordinates.
rust
pub fn put_coordinates() -> [(usize, usize); 36] 

After the preceding step (step1), **where the main program**(lib.rs) initialized matrixnum with consecutive numbers, it calls the external user function 'put_coordinates.' <br>
This function initializes (the 'coordinates' of) the corresponding cell (i, j) where there is NO transaction. <br>
The convention is that the value 9999 in the cell (i:0..., j:0...) means that the transaction (i, j) does not exist.

### How to code the put_coordinates
For adding a new function, you must first draw the diagram of the FSM model; this is the easiest way!<br>
Note: Drawing the FSM model indicates that someone is modeling a new application. <br>
This individual is referred to, in the context of KMAC, as the 'builder,' working according to the requirements specified by a 'business user.' See [KMAC actors use cases](https://github.com/huitemagico/kmac/wiki/KMAC-actors-use-cases).<br>
Next, the "builder" 'code' the transactions in the matrix (on paper).<br>
If there is a transaction between (i and j), then the order (consecutive ordering beginning at (0,0) = 1, (0,1) = 2, and so on) of the cell is placed in mat(i, j).<br>

If 9999 is placed (blank in the matrix in the following figure), it means that there is NO transaction.<br>
If the cell (i, j) has a <number value>, that means it is 'transaction <number value>.<br>

The result is, for example:

### The matrix for Vending Machine
Note1: please refer to [command shell transactions](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-the-sequence-of-command-shell-transactions-takeaways) <br>
For example, the text command [svb1adr.sh](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#svb1adrsh-) correspond to function that set the machine from state 'B' to 'C', is an [Admin Flow](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature%3A-How-add-user-functions/_edit#admin-flow-function) transaction, and by means of translating the text command to functions number, correspond to function 3, being the [cell coordinates](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#2-conversion-from-transaction-name-to-transaction-number) number 9.<br>

### The transaction number vs the function number 
The 'transaction number' could be any integer from 1 to (number of rows) multiply by (number of columns) (matrixnum). This is not practical to core program, so I decided that the core works with an 'function number'. Therefore, the maximum number of functions the user could define is limited by the complexity of the FSM model, but in no way could be so big than (number of rows) multiply by (number of columns).<br>
That is the reason because is used the 'function number'. <br>
The number (first element of numbers array at the [dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results))  that the core answers, that is tested by the test (at December 24 2023 version) program is the TRANSACTION NUMBER (cell coordinates). For instance, the selcofblnd transaction has 17 as transaction number (cell coordinates, from (0,0) following by the rows, etc) and by 'user definition' correspond to 'function 7'.<br>
At the [dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results) there is no (at December 24) fixed place of 'Fn 7' (or other function) because of dynamic use of the dashboard. <br>

Note2: please refer to the [FSM diagram](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example)<br>
From A to A: Function 1 By definition, [ADMIN-SPV](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#admin-spv-function) function<br>
From A to B: Function 2 By definition, [ADMIN-SPV](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#admin-spv-function) function<br>
From B to C: Function 3 By definition, [ADMIN-SPV](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature:-How-add-user-functions#admin-spv-function) function<br>
From C to E: Function 7 User function<br>
From E to F: Function 8  User function<br>
From F to C: Function 9 [Admin FLOW](https://github.com/huitemagico/kmac/wiki/KMAC%E2%80%90extending-feature%3A-How-add-user-functions/_edit#admin-flow-function) function<br>

<pre>

|--------|--------|--------|--------|--------|--------|--------|
|--------|--------|--------|--------|--------|--------|--------|--------|
|        | A      | B      |  C     | D      | E      |    F   |        |
|--------|--------|--------|--------|--------|--------|--------|--------|
|        | 0      | 1      | 2      | 3      | 4      |  5     |        |
|--------|--------|--------|--------|--------|--------|--------|--------|
|--------|--------|--------|--------|--------|--------|--------|--------|
|    A   | 1 (1)  | 2 (2)  |        |        |        |        |   0    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    B   |        |        | 9(3)   |        |        |        |   1    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    C   |        |        | 15     |  16(4) |  17(7) |        |   2    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    D   | 19(5)  |        | 21 (6) |        |        |        |   3    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    E   |        |        |        |        |        |  30(8) |   4    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    F   |        |        |  33(9) |   *    |        |        |   5    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|        |        |        |        |        |        |        |        |
|--------|--------|--------|--------|--------|--------|--------|--------|
|        |        |        |        |        |        |        |        |
|--------|--------|--------|--------|--------|--------|--------|--------|

</pre>

### Steps
####    1. Find the trx in the matrix. 
Suppose the trx goes from E to F. <br>
 This way, the number of the cell is 30. (From F to C the number is 33) (From F to D the number is 34).
 Write in the paper matrix the numbers at the corresponding cells. These are the numbers 1... 30 at the matrix above.

####   2. Conversion from transaction "name" to transaction "number"

Note: the main (core) program (lib.rs) needs "transaction number" (no string type)
Note 2: This is only neccesary to user functions 
 For this, you have to edit the function **msj_t_num_usr** (message to number, user) function msj_t_num_usr, at kmackusermod.rs. <br>
 Edit this function to add a new user transaction.<br>

 NOTE: The number (obtained in the step above), is the *location of the transaction in the matrix*<br>
 **It is NOT the function number; it is the number of the cell.**<br>

Here, the translation is done from the name that you want give to the trx (string 6 characters) and the corresponding number in the matrix.<br>

For example, for the Vending Machine example, I define a trx *err01* that could happen in the state F (delivery of the coffee).<br>
This trx must set the machine to the state D (maintenance state). <br>
This way, in the matrix, the cell (F,D) corresponds to the coordinates (5,3), and the number of the cell is '34.'<br>
 In the function msj_t_num_usr, you must put the equivalence between the name and the number of the cell.

#### Edit the function put_corefunc()

Here it must put the trx  (matrix of the functions)<br>

(a) IMPORTANT NOTE: the values of the ADMIN FUNCTIONS of the setup the core machine MUST NOT BE MODIFIED! <br>
This means that the transactions (initial state to A state, A state to B state, A to A, B to B, B to A) are 'blocked.'
Anyway, you could ALSO redefine another completely different FSM model; in that way, you could modify the entire matrix.

Note: The fact that user functions AND admin functions share the same matrix can be seen as a restriction of the kmac2. However, as a design principle, one has to decide if a "new" transaction must be an "admin" trx or "user" trx. Therefore, it is impossible to have a collision of two transactions.

(b) The user could add new trx <br>

(c)  The number of the corresponding function (according to the assigned function numbers) will be, for example, 'function 8.'<br>
 Note: the function numbers should be consecutive, up to a maximum of 12 .<br>
 Technical note: This is the maximum supported by the core in the matrix of functions.<br>

For the 'err01' transaction, it corresponds to function '10,' as it is the first available number.<br>

Edit the function whose number corresponds to the number obtained above. For the 'err01' trx, edit 'function 10.'
 (pub fn function10)<br>

In the main 'core,' the functions are ready to be called the functions corresponding to numbers  (up to function 15).<br>
Note: Before setting the user function in the user module () these functions appears in the user module as “dummy functions”. <br>

#### Example
At the above matrix, you can see the following numbers:
<pre>
30(8)
</pre>

The '30' denotes the cell number 16 of the matrix (beginning from 1 at (0,0), and following row by row.
The '(8)'the 'function8'.  Note: the order of numbering of the functions, is related to the order of developing, NOT related to the order of the corresponding cell.<br>
Their coordinates are (E,F) (4,5).

If you read the kmacusermod.rs, you can see:
rust
pub fn function8(env:&Env )-> String {
    let sf8 = String::from_slice(&env, "BUYER PAYED");
    //payment done. It suppose the vending machine delivers the coffee right
    //in an more real simulation, these functions could return an abnormal result,
    //when for instance, the coffee not fill the cup.
    return sf8;
}

The functions must return an String, that should be published by the KMAC at [the KMAC dashboard](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results).

In this version of KMAC there is no error handling  at the main module.

### How the KMAC program ensures the correct flow of transactions.
 This means, in a broader context, that when there is a front-end program handling,(eventually, in the future :-D) for example, a keypad to input commands for the Vending Machine, these commands trigger the explained transactions.<br> The KMAC program internally checks the matrix of functions and transactions, ensuring that the "current" state of the FSM matches the one proposed by the incoming transaction.<br>
 In other words, the front end doesn't have to worry about validating the sequence of transactions; that is handled by the KMAC core.

## Types of functions
<br> Every transaction belong to one type of function. Or, every transaction has one "type".
### ADMIN-SPV Function
Supervisor function. Skip the FSM Flow. Doesnt matter in what state the machine is, the program obey this command.

### ADMIN-FLOW Function
Admin Flow function. Must follow the FSM Flow.The KMAC core guarantees this.

### User Function
Must follow the FSM Flow.The KMAC core guarantees this.


