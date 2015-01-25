* Numbers are kept in computer hardware as a series of high and low electronic signals, and so they are considered base 2 numbers (binary numbers). A single digit of binary number is thus the “atom” of computing, since all information is composed of binary digits or bits. This fundamental building block can be one of two values, which can be thought of as several alternatives: high or low, on or off, true or false, or 1 or 0.
* Instructions are also kept in the computer as a series of high and low electronic signals and may be represented as numbers. In fact, each piece of an instruction can be considered as an individual number, and placing these numbers side by side forms the instruction.
* Inside computers, everything is a number and these numbers are stored with a fixed size : 8 bit bytes, 16 bit half-words, 32 bit words and 64 bit double words. Today's machines are using binary arithmetic. Integer and floating-point operations can lead to results too big to store within their representations, which causes overflow/underflow.
* We call the numeric version of instructions machine language and a sequence of such instructions machine code. Machine Language is a binary representation used for communication within a computer system.
<img src="https://cloud.githubusercontent.com/assets/5885065/5886303/96925b14-a34c-11e4-8b84-41a820378a01.jpg"
 alt="algo Logo" title="algo" align="right" />
* We avoid the tedium of reading and writing long, tedious strings of binary numbers by using a higher base than binary that converts easily into binary. Since almost all computer data sizes are multiples of 4, hexadecimal (base 16) numbers are popular. Since base 16 is a power of 2, we can trivially convert by replacing each group of four binary digits by a single hexadecimal digit, and vice verse.
* **Binary-to-Hexadecimal Conversion and Back:** Use this conversion table to convert this hexadecimal number to binary and vice verse:

    a. Convert 0xECA8 6420 to binary. Using the conversion table we get:
0b1110 1100 1010 1000 0110 0100 0010 0000

    b. Convert 0b0001 0011 0101 0111 1001 1011 1101 1111 to hexadecimal.
	Using conversion table we get 0x1357 9BDF.
* If we have an n-digit unsigned numerals D(n-1), D(n-2),...D(0) in radix(or base) r, then the value of that numeral is SUM(from 0 to n-1) of r^(i)*D(i).
* **Convert hexadecimal to decimal** example: 0xFFF = 15 * 16^2 + 15 * 16^1 + 15 * 16^0.
* We can have signed and unsigned integers. In C/C++ we have unsigned integers, which are used for addresses. Unsigned integers in 32 bit word represent 0 to 2^32 - 1. Signed numbers in C want 1/2 numbers<0, want 1/2 numbers>0 and want one 0.
* Two's complement treats 0 as positive, so 32 bit word represents 2^32 integers from -2^31 to (2^31)-1 and note that one negative number does not have its positive version. Every computer uses two's complement now. Most significant bit(leftmost) is the sign bit, since 0 means positive(including 0) and 1 means negative
* Today’s computers are built on two key principles:

   1. *Instructions are represented as numbers.*
   2. *Programs are stored in memory to be read or written, just like numbers.*