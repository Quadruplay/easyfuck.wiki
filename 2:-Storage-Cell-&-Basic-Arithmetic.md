In this lesson arithmetic will be explained, but first the **storage cell** needs to be addressed. The storage cell is a cell separate from the array that can hold any 8 bit value. 3 commands exist that let you interact with the storage cell: `$`, `!`, and `S`. 

|Command|Function|
|-|-|
| `$` | Copies the value of the cell at the pointer and inputs it into the storage cell. |
| `!` | Copies the value from the storage cell and inputs it into the cell at the pointer. |
| `S` | Swaps the values of the storage cell and the cell at the pointer.|

Now onto arithmetic. A plethora of commands can be used for arithmetic operations, the commands being: `=`, `_`, `*`, `/`, `\`, `%`, and `:`.

|Command|Function|
|-|-|
|`=` |Adds the value of the storage cell to the cell at the pointer.
|`_` |Subtracts the value of the storage cell from the cell at the pointer
|`*` |Multiplies the cell at the pointer with the storage cell.
|`/` |Divides the cell at the pointer by the storage cell.
|`\` |Takes the square root of the cell at the pointer.
|`%` |Returns the remainder of dividing the cell at the pointer by the storage cell.
|`:` |Returns the maximum value of the storage cell and the cell at the pointer.

The output of all arithmetic operations is returned into the cell at the pointer. Division by 0 acts like division by 256, so in other words it simply sets the cell to 0.
All is fine and dandy until input and output are considered. While it is possible to calculate the actual value when the user inputs a `5`, it is not desirable to have to convert ascii codes into their corresponding numbers especially when a 2 or 3 digit number is required. For this reason 2 new I/O commands have been introduced: `"` and `'`. 

|Command|Function|
|-|-|
|`"` |Takes in a number in the range 0-255 from the user and sets the cell at the pointer to it.
|`'` |Outputs the value of the cell at the pointer as an unsigned integer.

And finally for easy access to large numbers the following commands are introduced: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `A`, `B`, `C`, `D`, `E`, and `F`. Every one of them sets the cell at the pointer to the corresponding hex value multiplied by 16.

|Command|Function|
|-|-|
|`0`|Sets the cell at the pointer to 0.|
|`1`|Sets the cell at the pointer to 16.|
|`2`|Sets the cell at the pointer to 32.|
|`3`|Sets the cell at the pointer to 48.|
|`4`|Sets the cell at the pointer to 64.|
|`5`|Sets the cell at the pointer to 80.|
|`6`|Sets the cell at the pointer to 96.|
|`7`|Sets the cell at the pointer to 112.|
|`8`|Sets the cell at the pointer to 128.|
|`9`|Sets the cell at the pointer to 144.|
|`A`|Sets the cell at the pointer to 160.|
|`B`|Sets the cell at the pointer to 176.|
|`C`|Sets the cell at the pointer to 192.|
|`D`|Sets the cell at the pointer to 208.|
|`E`|Sets the cell at the pointer to 224.|
|`F`|Sets the cell at the pointer to 240.|

Bonus command: `;` lets you skip code execution past the nearest `]` to the right, effectively breaking out of a while loop. This lets you do simple if statements whose condition is the truthiness of the cell at the pointer like so:
```
[
    code goes here
;]
```

EXERCISES:

1. Create a program that returns the ascii code of the inputted character.
2. Create a truth machine. A truth machine is a program that takes in a number and: on a 0 it prints it back and halts; on anything else it prints 1s forever.
3. Create a program that takes in 2 integers a and b and returns the following: [a/b][SPACE][a%b]. The ascii code for a space is 32. Test cases: 
  * 100 3 should return 33 1
  * 49 5 should return 9 4
4. Create a program that determines if the given number is prime. It should return 1 if it is and 0 if it isn't.
<details> 
  <summary>SOLUTIONS:</summary>

  1. <code>,'</code>

  2. <code>"$/[']'</code>

  2. <code>"$>!>"$<%</'2.>'</code>

  3. <code>"$>!>!-[>+<;]+\\-[+$<%[>>[+;]<<;]>>[-;]<<<$>!>--]>'</code>
</details>

[Lesson 1 <](https://github.com/Quadruplay/easyfuck/wiki/1:-Basic-Commands-and-Memory-Structure) [> Lesson 3](https://github.com/Quadruplay/easyfuck/wiki/3:-Conditionals,-functions,-and-advanced-pointer-movement)