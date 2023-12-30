# About 
This page is takeaways about the ["Dashboard utility"](https://github.com/huitemagico/kmac/wiki/Design-Patterns#coding-the-kmac-dashboard-utility-for-inspecting-results) <br>
<br>
See the[Dashboard explanation](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#the-vending-machine-example-version-december-19-2023-output-example-and-explanation)
<br>

### The State before transaction action 
Is at the place number "0", see the example below. In this case, shows the [invalid sequence](https://github.com/huitemagico/kmac/wiki/Valid-Transaction-sequences) of two consecutives "selcofblnd" commands.<br>
<pre>
$ selco*
[["C","input user =stored B1STAD","input user <>stored KSTADR","???","Fn 7","SELECTED COFFEE BLEND!",
"USER Function Proc OK","kmac v3.0 = final deliverable2= December 19 20:49:-2023","svb1adr",
"selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
</pre>
<br>
The output above shows an valid sequence with "selcofblnd"command. The state before the transaction was "C" state.

<pre>
$ selco*
[["E","input user =stored B1STAD","input user <>stored KSTADR","Trx NOT in FLOW!",
"Fn 7","USER Function Error","E","kmac v3.0 = final deliverable2= December 19 20:49:-2023",
"selcofblnd","selcofblnd","numm msg",".",".",".",".",".","."],[17,0,0,1,0,1,2,1,2,3,2,3,4,2,4,7,3,0,5,0]]
</pre>
<br>
The output above shows an [invalid sequence](https://github.com/huitemagico/kmac/wiki/Valid-Transaction-sequences) with "selcofblnd"command. The state before the transaction was "E" state, and remains in that state.


## Dashboard and test
See [testing KMAC](https://github.com/huitemagico/kmac/wiki/KMAC-User-Manual#cargo-test-the-program-how-to)