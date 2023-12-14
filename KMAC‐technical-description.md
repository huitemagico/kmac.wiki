# KMAC-technical description
Rev December 13, 2023
About this page: has the description of the main modules of KMAC

## The flow diagram of KMAC
                                           
![kmac Data Flow Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmacflowdiagram01.png)

This [data flow](https://github.com/huitemagico/kmac/wiki/Design-Patterns#design-the-old-data-flow-diagram) shows the main blocks of the lib.rs (main program)

## The KMAC architecture diagram

![kmac Architecture Diagram](https://github.com/huitemagico/kmac/blob/main/pictures/kmac03.vpd.png)

## Modules
After you have download the kmac from github, you has the lib.rs, test.rs, kmacusermod.rs

The kmacusermod.rs is the main part that the user can modify for obtain another system.

## Some Functions Explained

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
This function is interesting because it establishes the separation between the functions of the 'main' or 'core' and the user functions. KMAC suggests that functions 1, 2, and 3 (cldrst, rstkadm, svb1ad) are exclusive to the main and should not be manipulated in the user module. Of course, the main program cannot be manipulated either. <br>
This specific function is translating the message (transaction) 'select coffee blend,' which is a user function. <br>
In other words, another system built with KMAC will have another function; it doesn't have to have a 'select coffee blend' function.<br>
But in this function, a user message is being translated, which is 'select coffee blend,' so it needs to be explained why it's like this.<br>
 I've left this 'bug' as it, because the main program **later** calls the external function that translates messages, overwriting the previous value. Therefore, it's a way to verify that the logic remains correct in the main.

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

