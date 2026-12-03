# Lab 03: The Pipeline Detective

**Student name:** YOUR NAME HERE

## Instructions

1. Run `make sim` from the repository root.
2. Open the generated `dump.vcd` in Surfer.
3. Use Writeback and Execute signals to investigate the five mystery instructions.
4. Record what you observed. Explain any interpretation with evidence from the waveform.

## Clue collection

Use `WB_write_en` to locate each meaningful register write. At each event, record the cycle, destination register, and value. Register addresses may appear in hexadecimal or decimal. For example, `0xa` is register `X10`.

| Instruction # | Cycle reaching WB | Destination register (`WB_rd_addr`) | Value written (`WB_ex_out`) |
|---|---:|---|---:|
| 1 | 5| 9| 7|
| 2 | 9| 10| 12|
| 3 | 13| 11| 19|
| 4 | 17| 12| 15|
| 5 | 21| 13| 15|

#1 - Cycle 5, register dest is 9, WB_ex_out is 7,

If a value does not match your expectations, record what appeared and check the signal format, scope, and cursor position before changing your answer.

## Datapath deduction

### Instruction 3

Inspect the Execute-stage activity for Instruction 3 and compare it with the corresponding Writeback result.

**What values entered the ALU? Identify the signals you used.**

> Answer: alu_out 19

**What operation best explains those inputs and the result? Show the calculation or logical relationship.**

> Answer: Based on the EX_exec_m = 12 and EX_exec_n = 7 and alu_out = 19, we can assume that we are working with an ADD opcode

### Instruction 4


**What Execute-stage evidence supports your interpretation of Instruction 4?**

> Answer: based on the EX_exec_m = 4 and EX_exec_n = 19 and alu_out = 15, we can assume we are working with a SUB opcode

### Instruction 5

**What Execute-stage evidence supports your interpretation of Instruction 5?**

> Answer: based on the EX_exec_m = 7, and exec_n = 15, and alu_out = 15, we can assume that some sort of choice was made to take the value of n.

## Reading the waveform yourself

These questions require you to inspect your own waveform.

**1. What cycle does Instruction 1 reach Writeback? What cycle does Instruction 2 reach Writeback?**

> Instruction 1: 5
>
> Instruction 2: 9

**2. How many cycles apart are consecutive Writeback events? What in the program accounts for that spacing?**

> Answer: 4, because of the time taken in between writebacks to fetch, execute, etc.

## Reconstructed instruction sequence

Write your best-supported assembly interpretation. Include the destination register and the source register or immediate for each instruction.

```assembly
// 1. LDR X9, #X7
// 2. LDR X10, #12
// 3. ADD X11, X9, X10
// 4. SUB X12, X11, #4
// 5. ORR X13, X12, X9
```

## Evidence and confidence

Which signals gave you the strongest evidence? Where are you least certain, and what additional signal or observation would help you decide?

> Answer: ex_out, exec_m, exec_n were helpful in deciphering what instruction was being used. I am least certain about the ORR
