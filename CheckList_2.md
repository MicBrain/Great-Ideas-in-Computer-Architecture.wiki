Understand that:

* Unlike Java, C is a function oriented language; it is based around functions and a unit of programming in C is a function.
* There is no garbage collection in C; programmers should do all that stuff manually
* Understand the difference between the address and the value stored in that address.
* int *x - Tells compiler that variable x is address of an int.
* x = &y - Tells compiler to assign the address of y to x. & is called an "address operator" in this context.
* z = *x - Tells compiler to assign the value at address in x to z. * called the "dereference operator" in this context.
* To avoid crashing your program, you should always initialize pointers before you use them. 
* It is always a good practice to assign a NULL value to a pointer variable in case you do not have exact address to be assigned. This is done at the time of variable declaration. A pointer that is assigned NULL is called a null pointer.
* There are four arithmetic operators that can be used on pointers: ++, --, +, and -
* Main components of a computer - Processor(brain of the computer), Memory, I/O systems.
* In C language there is a difference between ++i and i++. ++i will increment the value of i, and then return the incremented value. i++ will increment the value of i, but return the original value that i held before being incremented.