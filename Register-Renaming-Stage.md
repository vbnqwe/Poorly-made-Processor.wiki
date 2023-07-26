I'll try to explain this stage to the best of my ability, but this stage is quite complicated for me. I am also using this page to write down my thoughts so it may make more sense to me than whoever reads this.

This implementation works by having an architectural register file (ARF) which is used to store successfully completed instructions and a reorder buffer (ROB). On each clock pulse, up to 4 instructions will need to access data and be assigned a destination in the ROB. The ROB acts as an intermediate place to store instructions for out of order execution and for instructions that finish early (ie: if you have a write and an add, the add will probably finish early, but since they run in parallel the add can be stored in the ROB while it waits for the write to be completed). Whenever the oldest instruction is completed, it will write the value from the ROB to the ARF, meaning that the instruction is fully completed. Multiple instructions can be committed (process described in last sentence), up to 8 in a single cycle. 

Reading registers is fairly annoying in my opinion, as because this is a superscalar processer, the source registers may change in a single cycle which means that you may need to read a register from the ROB that has just been assigned (ie: r1 = r2 + r3 is the first instruction, r4 = r1 + r3 is the second). The fact that the register may not have any value yet is solved in the issue stage, so it is not an issue by the way. As a result, an additional module know as the read_logic module (RLM) is used, which will essentially take a "screenshot" of the part of the ROB and ARF needed, and will then calculate what registers will need to be accessed on its own. It will then output these values to the ROB and ARF, and select the correct values/registers.

Some diagrams to help illustrate how this works:  
  
Diagram 1 - simple situation  
    Valid Completed  
000 0     0  
001 0     0  
002 1     1 <-- oldest  
003 1     0  
...  
065 1     0  
066 1     0 <-- newest  
067 0     0  
068 0     0  
On next clock pulse, oldest will commit reg 2, and newest will allocate new registers (so 67, 68, 69 and 70 may all be valid, while 002 will be no longer be a valid entry)  
  
  
Diagram 2 - full buffer  
    Valid Completed  
126 1     0  
127 1     0  
000 1     0 <-- newest  
001 0     0  
002 1     0 <-- oldest  
003 1     1  
004 1     1  
If you have 2 instructions that require destination registers, then the ROB is full, as there is only a single available register. Also showcases the wrapping of the buffer.  