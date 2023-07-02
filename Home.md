Welcome to the Superscalar-Risc-V wiki!
Never use one of these wiki things but hopefully this turns out well.
Main purpose of this project is just to try to understand how a superscalar RISC-V processor would work. Hopefully with out of order execution. Also am hoping that school doesn't take up too much of my time but we'll see.
Hopefully, I will be able to test out some programs on a physical FPGA to see if this works. Also saw on reddit that some people managed to get linux running on fpgas, although I don't think that this will work well enough (or my FPGA is anywhere near large enough).

At the moment, the general design for the pipeline looks like:
1. Fetch
2. Decode
3. Rename
4. Issue
5. Execute
6. Memory access
7. Write back
*Decode and rename might be combined down the line, might add more stages as I am still learning about more complicated computer architecture.

Working on rename stage write now, which will contain an architectural register file, along with a ROB that it will point to for physical registers.
I have some diagrams but they kinda suck so I am not going to add them here.