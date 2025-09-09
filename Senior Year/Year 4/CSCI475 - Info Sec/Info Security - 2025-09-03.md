 #notes #CSCI #InfoSec 

# Buffer Overflows

Process attempts to store data beyond the limits of a fixed sized buffer

Corruption of program data 
Unexpected transfer of control
Arbitrary code execution

strcpy(dest, src)
	Assumes bound checking before copy

### What Happens?
```c
char x = 5;
char buffer[5];

strcpy(buffer, "TooMany");

cout << x;
```

![[Screenshot 2025-09-03 at 11.13.57 AM.png]]


### A good buffer overflow
#### Alters return pointer

![[Screenshot 2025-09-03 at 11.22.19 AM.png]]

This one would result in a segfault cuz g isn't a valid memory address


![[Screenshot 2025-09-03 at 11.22.59 AM.png]]


This is really hard to do cuz so many vars can change the size of the program
![[Screenshot 2025-09-03 at 11.26.26 AM.png]]
#### USE A NOP 

NOP - no operations 

Opcode is x90

![[Screenshot 2025-09-03 at 11.26.58 AM.png]]

### Addressing them (haha get it)

Memory safe functions

Memory safe languages 

Making the condition of a buffer overflow more challenging
	Putting code into memory
	Finding return address
	Changing instruction pointer

#### Make a canary
![[Screenshot 2025-09-03 at 11.32.02 AM.png]]

Terminator canary
	Null or -1 - values that can't be passed to most functions
Random canary

Random XOR canary
	Like a random one but its XORed with another key
#### Making it hard to find return address of malicious code

##### ASLR - Address Space Layout Randomization
	Randomize important parts of memory (location of stack, heap, etc)  
	Have to guess correctly and an incorrect guess results in crash

![[Screenshot 2025-09-03 at 11.39.42 AM.png]]

