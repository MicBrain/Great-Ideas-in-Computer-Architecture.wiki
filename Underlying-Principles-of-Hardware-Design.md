Here are four underlying principles of hardware design:

Design Principle 1: Simplicity favors regularity: fixed size instructions, 3 register operands in every arithmetic operation, keeping the register fields at the same place in every instruction format.

Design Principle 2: Smaller is faster: 32 registers only.

Design Principle 3: Make the common case fast: Larger addresses and constants in instructions and keeping all instructions the same length.

Design Principle 4: Good design demands good compromises: - PC-relative addressing for branches and immediate addressing for constant operands.