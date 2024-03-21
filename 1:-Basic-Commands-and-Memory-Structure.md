In this lesson, 9 commands will be shown: `< > + - . , [ ] @`.

Those who've meddled with brainfuck will likely recognize the first 8. They function mostly the same with a few differences and similarly to brainfuck, easyfuck uses a **pointer** to operate on an array of unsigned bounded 8-bit integers called **cells**. By default the pointer points to the first cell and the array contains only one:

```
MEMORY    [000]
POINTER     ^
```

Many commands are available through which the value of the cell at the pointer can be manipulated, the most basic of which are `+` and `-`. The `+` command increments the value, while `-` decrements it.

Consider the following program:

`--+++`

Let's go through each command one-by-one:

```
COMMAND:
MEMORY    [000]
POINTER     ^

COMMAND: -
MEMORY    [255]
POINTER     ^

COMMAND: -
MEMORY    [254]
POINTER     ^

COMMAND: +
MEMORY    [255]
POINTER     ^

COMMAND: +
MEMORY    [000]
POINTER     ^

COMMAND: +
MEMORY    [001]
POINTER     ^
```

As you may have noticed, the value loops around when going over 255, or below 0. This is caused due to the cells being bounded. Now that we know the basics of manipulating the data of one cell, it would be nice to go to others to do the same if there were any as by default only one is available. The 2 commands used for moving along the array are `<` and `>`. The `<` command moves the pointer one cell to the left, while the `>` command moves it one cell to the right. But since we have no cells to the left or the right, let's discuss their behavior in such cases.

If there's no cells to the left, the `<` command will instead loop to the farthest cell to the right.

If there's no cells to the right, the `>` command will create one. The newly created cell will hold the value of 0.

This means this program:

`><<`

will do this:

```
COMMAND:
MEMORY    [000]
POINTER     ^

COMMAND: >
MEMORY    [000][000]
POINTER          ^

COMMAND: <
MEMORY    [000][000]
POINTER     ^

COMMAND: <
MEMORY    [000][000]
POINTER          ^
```

Now let's introduce the `@` command. It is used to exit the program (*except in certain cases which are not of concern at the current moment*) and to mark the end of the code. Every character after the last `@` is used to initialize the array, which means the array need not necessarily start with just one 0-valued cell. The following program (featuring no code) will initialize the array to contain the ascii values of the phrase "Hello, World!":

```
@Hello, World!
```

```
COMMAND: 
MEMORY    [072][101][108][108][111][044][032][087][111][114][108][100][033]
POINTER     ^

COMMAND: @
MEMORY    [072][101][108][108][111][044][032][087][111][114][108][100][033]
POINTER     ^
```

The next useful step would be to allow us to iterate over the text. While `>>>>>>>>>>>>@Hello, World!` certainly accesses every cell, it won't be so if the string becomes longer, and even though the amount of `>`s can be adjusted, writing thousands of `>`s in case of *very* long strings is not desired. This is where the next 2 commands come in: `[` and `]`. There always is the same amount of `[`s as `]`s because they always come in pairs and their functionality is dependent on their location in the program. The `[` command skips the program execution to its corresponding `]` if and only if the value of the cell at the pointer is equal to 0. The `]` command moves the program execution back to its corresponding `[` if and only if the value of the cell at the pointer is not equal to 0. This lets us iterate over a string of any length like so:

```[>]@Hello, World!```

The program above will move the pointer to the right until it produces a new cell, which due to containing the value 0 will not move the execution back to `[`, ending the program on `@`.

Now with the ability to iterate over a string of any length, it would be nice to output it, which is where the next 2 commands come in: `,` and `.`. The `,` command takes in a single character from the user and stores its Unicode value modulo 256 in the cell at the pointer, while the `.` command outputs a Unicode value based on the value stored in the cell at the pointer. This lets us finally print "Hello, World!"

```[>.]@Hello, World!```


EXERCISES:
1. Write a program that takes in a character and outputs a character whose value is 8 less than the inputted character, repeating the cycle of input, change, output infinitely. Input the following sequence to know if you were successful: `[}kkm{{`. NOTE: since your program is going to be running in an infinite loop, input ctrl+c to terminate the program by hand.
2. Write a program with this initializer data: `@!dlroW ,olleH`. The program must output "Hello, World!". Afterwards, swap the initializer data to `@!dlroW ,eybdooG` and run it again **without changing the code**. The program must now output "Goodbye, World!"
3. Write a program that implements a truth-machine. A truth machine is a program that takes in either a 0 or a 1. On a 0, it outputs it back and terminates; on a 1, it outputs it back repeatedly in an infinite loop. Bonus points if inputting anything else prints infinite 1s just as 1 would. HINT: the ascii code for 0 is 48, which can be obtained through multiplying 6 and 8.