In easyfuck there exists an overflow flag. Its value can be either true of false and every command sets it to false except in certain cases where the flag is set to true. The cases are as follows:

|Command|Circumstance|
|-|-|
|`<`|The pointer was looped around.|
|`>`|A new cell was created.|
|`+`|The value of the cell at the pointer went over 255.|
|`-`|The value of the cell at the pointer went under 0.|
|`=`|The value of the cell at the pointer went over 255.|
|`_`|The value of the cell at the pointer went under 0.|
|`*`|The value of the cell at the pointer went over 255.|

The overflow flag interacts with a special command: `` ` ``. It skips the next command unless the overflow flag is set to true. This is useful for making conditional statements or when you need to enter a loop despite the cell being zero. For example you could use it to print all odd numbers without worrying about the cell at the pointer never reaching 0 (since 255+2=1 when considering 8 bit bound integers).
```
`[+'+] #this prints all odd numbers
```
In the example above the `` ` `` is used for entering into the loop regardless of the value at the pointer. In the example below it is used to exit the loop conditionally.
```
+['+`;+] #this prints all odd numbers
```
You may have noticed a new command: `#`. It is used to mark comments which go from `#` to the end of the line.

Notice what happens in this situation: ``` `` ```. If the flag is set to true, the first `` ` `` sets it to false and the second one skips the command. If the flag is set to false, the first `` ` `` skips the straight to the command after the second one. This means that putting two `` ` ``s together inverts their functionality.

Now onto functions: let's say you have a long piece of code that repeats throughout the program you're writing. That's where functions come in. Simply wrap the code in `(    )` slap a lowercase letter before it and voila, you've just assigned that piece of code to the letter. Now all that's left to do is replace all occurences of that long piece of code with the correct letter.
```
i(S+S) #from now on the letter i can be used to increment the value of the storage cell
```

Functions can be freely reassigned using the same syntax.

This also lets you skip more code with the `` ` `` command, as all the code is packed into a single command. What if you need to skip a lot of code but don't want to declare a function? That's where lambdas come in.
```
`([.-]) #the ` command will skip everything in the parentheses
```

Lambdas(and functions) just like loops can be escaped using the `;` command, but what if you're in a loop in a lambda(or a function)? Just use `@`. The `@` command if inside a function will break out of it instead of terminating the program. To terminate the program regardless of functions, use `X`.

|Command|Function|
|-|-|
|`X`|Terminates the program.|
|`@`|Breaks out of a function/lambda, if not in one, acts like `X`. Every character after the last `@` will not be executed and will instead initialize the memory array.|
|`;`|Breaks out of a loop, if not in one, acts like `@`.|

Now onto the last 3 commands of this lesson. 2 of them can set the overflow flag, so keep that in mind.

|Command|Function|Flag is set to true if|
|-|-|-|
|`J`|Moves the pointer to the first cell|-|
|`U`|Deletes the last cell. If the pointer is pointing at the removed cell, it simply sets it to 0.|The cell is not removed due to the pointer's position|
|`P`|Moves the pointer to the right by the signed value of the cell at the pointer. When going below the first cell, it loops around. When going above the last cell, all the non-existent cells it passes over are created and set to 0.|It loops around or creates new cells.|

EXERCISES:

1. Create a program that uses recursion to calculate N factorial. N is determined by user input. If the number overflows, return 0.
2. Create a program that uses recursion to calculate the Nth Fibonacci number. N is determined by user input. If the number overflows, return 0.
3. Create function r that removes all the cells leaving only one and setting it to 0.
<details> 
  <summary>SOLUTIONS:</summary>

  1.
```
f(--`@+$>*`(0'X)<f)"+>+<f>'@
```

  2.
```
f(J-`@>>>$<S<!>>=`(0'X)f)
"-`(+'X)-`(++'X)>>+>+fJ>>>'@
```

  3. 
```
r(JU``r)    #may cause an error due to too many functions running at once
r(J1[U``1]) #here's an errorless version. the 1s are there to ensure the loop is entered and doesn't exit prematurely
r(J[U])     #here's a simplified version of the one above that only works if every cell is nonzero
```
</details>

[Lesson 2 <](https://github.com/Quadruplay/easyfuck/wiki/2:-Storage-Cell-&-Basic-Arithmetic) [> Lesson 4](https://github.com/Quadruplay/easyfuck/wiki/4:-Advanced-Arithmetic,-Bi%E2%80%90Cells-and-Bitwise-Operations)