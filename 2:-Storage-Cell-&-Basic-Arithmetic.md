In this lesson Arithmetic will be explained, but first the **storage cell** needs to be addressed. The storage cell is a cell separate from the array that can hold any 8 bit value. 3 commands exist that let you interact with the storage cell: `$`, `!`, and `S`. 

The `$` command copies the value of the cell at the pointer and inputs it into the storage cell. 

The `!` command copies the value from the storage cell and inputs it into the cell at the pointer. 

The `S` command swaps the values of the storage cell and the cell at the pointer.

Now onto arithmetic. A plethora of commands can be used for arithmetic operations, the commands being: `=`, `_`, `*`, `/`, `\`, `%`, and `:`.

The `=` command adds the value of the storage cell to the cell at the pointer.

The `_` command subtracts the value of the storage cell from the cell at the pointer

The `*` command multiplies the cell at the pointer with the storage cell.

The `/` command divides the cell at the pointer by the storage cell.

The `\` command takes the square root of the cell at the pointer.

The `%` command returns the remainder of dividing the cell at the pointer by the storage cell.

The `:` command returns the maximum value of the storage cell and the cell at the pointer.

The output of all arithmetic operations is returned into the cell at the pointer. Division by 0 simply sets the cell to 0.

All is fine and dandy until input and output are considered. While it is possible to calculate the actual value when the user inputs a `5`, it is not desirable to have to convert ascii codes into their corresponding numbers especially when a 2 or 3 digit number is required. For this reason 2 new I/O commands have been introduced: `"` and `'`. 

The `"` command takes in a number in the range 0-255 from the user and sets the cell at the pointer to it.

The `'` command outputs the value of the cell at the pointer as an unsigned integer.

And finally for easy access to large numbers the following commands are introduced: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `A`, `B`, `C`, `D`, `E`, and `F`. Every one of them sets the cell at the pointer to the corresponding hex value multiplied by 16. For example `A` sets the cell at the pointer to 160 since 0xA = 0d10 and 10*16 = 160.

Bonus command: `;` lets you skip code execution past the nearest `]` to the right, effectively breaking out of a while loop. This lets you do simple if statements whose condition is the truthiness of the cell at the pointer like so:
```
[
    code goes here
;]
```

EXERCISES:

1. Create a program that returns the ascii code of the inputted character.
2. Create a program that takes in 2 integers a and b and returns the following: [a/b][SPACE][a%b]. The ascii code for a space is 32. Test cases: 
  * 100 3 should return 33 1
  * 49 5 should return 9 4
3. Create a program that determines if the given number is prime. It should return 1 if it is and 0 if it isn't.
<details> 
  <summary>SOLUTIONS:</summary>

  1. <code>,'</code>

  2. <code>"$>!>"$<%</'2.>'</code>

  3. <code>"$>!>!-[>+<;]+\-[+$<%[>>[+;]<<;]>>[-;]<<<$>!>--]>'</code>
</details>

[Lesson 1 <](https://github.com/Quadruplay/easyfuck/wiki/1:-Basic-Commands-and-Memory-Structure)