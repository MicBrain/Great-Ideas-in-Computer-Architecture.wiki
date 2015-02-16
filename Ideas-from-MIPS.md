* Arithmetic operations occur only on registers in MIPS instructions; thus, MIPS must include instructions that transfer data between memory and registers. Such instructions are called data transfer instructions. To access a word in memory, the instruction must supply the memory address.
* The data transfer instruction that copies data from memory to a register is traditionally called load.  The actual MIPS name for this instruction is lw,standing for load word. 
* The constant in a data transfer instruction is called the offset, and the register added to form the address is called the base register.
* In MIPS, words must start at addresses that are multiples of 4. This requirement is called an alignment restriction, and many architectures have it. 
* The instruction complementary to load is traditionally called store; it copies data from a register to memory. The actual MIPS name is sw,standing for store word.
* Many programs have more variables than computers have registers. Consequently, the compiler tries to keep the most frequently used variables in registers and places the rest in memory, using loads and stores to move variables between registers and memory. The process of putting less commonly used variables (or those needed later) into memory is called spilling registers. 


