# HOW TO ADD A USER TRX 
## 0. Understand the “matrix”.
Transaction & Function Matrix" (matrixnum + corefunc)
Note: There are TWO matrices: matrixnum (trx) and corefunc (functions)

## M A T R I X N U M
### The matrixnum defined at lib.rs
The matrixnum are defined and initialized in the main program, block
 
MATRIXNUM (step1) fill matrix with consecutive numbers

Note: The user MUST NOT edit the main program lib.rs.

### The matrixnum setting by the user function put_coordinates
This function is called from the main program at block
"matrixnum (step 2) put 99999 WHERE NO EXISTS trx BEGIN"

### How it works: 
In main module,the  transactions *are understood* as follows, by means of matrixnum:
Note: The setting of the matrixnum is done at the kmacusermod user module, function  put_coordinates
rust
pub fn put_coordinates() -> [(usize, usize); 36] 

After the step above (step1), where the main made the init of matrixnum with consecutive numbers, the main program call the external user function "put_coordinates". <br>
This function init (the "coordinates") corresponding cell (i,j)  *where NO exists transaction* <br>
The convention is that the value  9999 in cell (i:0...,j:0..) means that the trx (i,j) does not exist.

### How to code the put_coordinates
    For adding new function you first must draw the diagram of the FSM model, this is the easiest way!.
    Next you "code" the transactions in the matrix (in paper).
    If there is a transaction between (i and j), then the order (consecutive ordering beginning at (0,0)=1, (0,1)=2 and so on ) of the cell is placed in mat(i, j).
    If 9999 is placed (blank in the matrix in the following figure) => it means that there is NO transaction.
    If the cell (i, j) has a <number value>, that means it is "transaction <number value>."
    The result is, for example:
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
|    C   |        |        | 15     |  16(4) |  17()  |        |   2    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    D   | 19(5)  |        | 21 (6) |        |        |        |   3    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    E   |        |        |        |        |        |  30*   |   4    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|    F   |        |        |        |   *    |        |        |   5    |
|--------|--------|--------|--------|--------|--------|--------|--------|
|        |        |        |        |        |        |        |        |
|--------|--------|--------|--------|--------|--------|--------|--------|
|        |        |        |        |        |        |        |        |
|--------|--------|--------|--------|--------|--------|--------|--------|

</pre>

    1. Find the trx in the matrix. Suppose the trx goes from E to F. 
 This way, the number of the cell is 30. (From F to C the number is 33) (From F to D the number is 34)

### Conversion from transaction "name" to transaction "number"
Note: the main (core) program (lib.rs) needs "transaction number"

    2. You have to edit the function msj_t_num_usr (message to number, user) function msj_t_num_usr. <br>
 Edit this function to add a new user transaction.<br>
 NOTE: The number returned must be the *location of the transaction in the matrix* (obtained in the step above)<br>
 NOTE: It is NOT the function number; it is the number of the cell.<br>

Here, the translation is done from the name that you want to the trx (string 6 characters) and the corresponding number in the matrix.<br>
For example, for the Vending Machine example, I define a trx *err01* that could happen in the state F (delivery of the coffee).<br>
This trx must set the machine to the state D (maintenance state). <br>
This way, in the matrix, the cell (F,D) corresponds to the coordinates (5,3), and the number of the cell is '34.'<br>
 In the function msj_t_num_usr, you must put the equivalence between the name and the number of the cell.



3. Edit the function put_corefunc()

Here it must put the trx  (matrix of the functions)<br>

(a) IMPORTANT NOTE: the values of the ADMIN FUNCTIONS of the setup the core machine MUST NOT BE MODIFIED! <br>
This means that the transactions (initial state to A state, A state to B state, A to A, B to B, B to A) are 'blocked.'
Anyway, you could ALSO redefine another completely different FSM model; in that way, you could modify the entire matrix.

Note: The fact that user functions AND admin functions share the same matrix can be seen as a restriction of the kmac2. However, as a design principle, one has to decide if a "new" transaction must be an "admin" trx or "user" trx. Therefore, it is impossible to have a collision of two transactions.

(b) The user could add new trx <br>

(c)  The number of the corresponding function (according to the assigned function numbers) will be, for example, 'function 8.'<br>
 Note: the function numbers should be consecutive, up to a maximum of 12 .<br>
 Technical note: This is the maximum supported by the core in the matrix of functions.<br>

For the 'err01' transaction, it corresponds to function '10,' as it is the first available number.

    4. Edit the function whose number corresponds to the number obtained above. For the 'err01' trx, edit 'function 10.'
rust
pub fn function10

    5. In the main 'core,' the functions are ready to be called the functions corresponding to numbers  (up to function 15).<br>
  Note: Before setting the user function in the user module () these functions appears as “dummy functions”
