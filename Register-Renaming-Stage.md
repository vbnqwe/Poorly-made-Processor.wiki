This stage is kind of complicated so this explanation may be subpar or incorrect and I apologize ahead of time for this. 

The main purpose of this is to add more registers to write to which solves some hazards. The way this works is by assigning every single destination register to a position in the reorder buffer (ROB). Rather than writing to the architectural register file (ARF) it will write to the ROB first whenever the instruction is completed in the write back stage. Whenever the oldest instruction in the ROB has its correct contents, it will then write this data to the ARF. This will ensure that every single instruction will have the correct register contents, regardless of how long an instruction takes.

Reading register contents is pretty straightforward. The registers needed to be read were already determined in the decode stage, meaning that the data can attempted to be read from the ARF. In the case that the data has not been committed, each ARF register has a tag pointing to the location in the ROB where the data either should be or was last committed from. The data can then be attempted to be read from this location, but if it cannot be found at this location, then forwarding, stalling or who knows what else must be used.

Going into my implementation a bit more, the ARF is similar to a standard register file except that each entry also will have a valid bit along with a tag. This tag will be used if the valid bit is 0 (aka if the correct contents are in the ROB). During reads, if the data is in the ROB this tag will be used to access the appropriate register. 

Meanwhile, handling destination registers is much more complicated. The ROB that stores all the physical registers has 128 entries, and wraps around. There are 2 important tags, the newest and the oldest tag. On each clock pulse, these values are saved to newest_prev and oldest_prev respectively. It is important to note that the number of instructions that require destination registers is an input for this stage. Using newest_prev, the next however many destination registers are check to see if they are currently used (ex: newest_prev is 42, 3 instructions require registers, so 43, 44 and 45 are checked). Whenever a register in the ROB is used, the valid_entry flag will be 1. If any of the registers check are used, then this stage will stall. Otherwise, these registers will set the valid_entry bit high, the complete_entry bit low, and store the ARF register it maps to. Newest is simultaneously updated to newest_prev + # of dest regs needed. Meanwhile, the 8 oldest registers will be check to see if they are completed by checking the complete_entry flag. Note that they will be written based off of oldness, so if the oldest is not ready but the rest are then no registers will be committed or if the 3 oldest, 4th oldest is not, and the 5-8 are ready, then only the 3 oldest are written. Whichever registers are committed will have their ARF valid bits set high, and the ROB physical registers complete_entry flags set low and valid_entry flags set low to signify that these registers are ready. An important thing to note is that all registers between newest and oldest should be valid entries, and ordered correctly from newest to oldest.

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