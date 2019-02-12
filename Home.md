[OTPメモ](OTPメモ)


[BEAM File Format](http://beam-wisdoms.clau.se/en/latest/indepth-beam-file.html)
==================================================================================================================

[[erlang-questions] Is there a good source for documentation on BEAM?](http://erlang.org/pipermail/erlang-questions/2012-May/066515.html)
==================================================================================================================



[File format for Beam R5 and later](http://www.erlang.se/~bjorn/beam_file_format.html)
==================================================================================================================

一部情報が古く、正確ではなくなっている。

[happi/theBeamBook](https://github.com/happi/theBeamBook)
==================================================================================================================



[The Erlang BEAM Virtual Machine Specification](http://www.cs-lab.org/historical_beam_instruction_set.html)
==================================================================================================================

* a return-address pointer, CP
* Frames are allocated and discarded by the A_op and D_op instructions with explicitly given frame size N.

2.2 Data Objects
-----------------

* a 32-bit unsigned word
* The tag (4-bit)
* The value part
  * The value part of a small integer is the integer itself. 
  * The value part of a big number integer is a pointer to a heap object containing the integer sign and number of words building the integer value.
  * The value part of a list is a pointer to two consecutive heap locations with two tagged objects (the head and tail of the list). 
  * The value part of a tuple is a pointer to a heap object containing tuple size followed by the tuple elements.
  * The value part of a float is a pointer to a heap object containing a two-word float value.
  * The value part of a process identifier is the process identifier itself. 

```c
#define SMALL          15              /* small integer       */
#define BIG            11              /* big integer pointer */
#define FLOAT           9              /* float pointer       */
#define ATOM            7              /* atom                */
#define REFER           6              /* reference           */
#define PORT            5              /* port                */
#define PID             3              /* process identifier  */
#define TUPLE           2              /* tuple pointer       */
#define NIL            (BIG + 16)      /* empty list          */
#define LIST            1              /* list pointer        */
#define ARITYVAL       10              /* tuple arity         */
#define MOVED          12              /* moved heap pointer  */
#define CATCH          THING           /* resumption address  */
#define THING          13              /* float value         */
#define BINARY         14              /* binary pointer      */
#define BLANK          ARITYVAL        /* blank local var     */
#define IC             SMALL           /* next instr. pointer */

#define CP0             0              /* CP pointer          */
#define CP4             4              /* CP pointer          */
#define CP8             8              /* CP pointer          */
#define CP12           12              /* CP pointer          */
```

[ZEAM (ZACKY's Elixir Abstract Machine)](https://github.com/zeam-vm/zeam)
==========================================================================



