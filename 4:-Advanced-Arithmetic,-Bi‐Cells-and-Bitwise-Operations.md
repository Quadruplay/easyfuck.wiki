A bi-cell is made up of 2 cells and it represents a 16 bit bounded unsigned integer. The bi-cell at the pointer refers to a bi-cell made up of the cell at the pointer and the cell to the left. 5 commands can be used for interacting with bi-cells:

|Command|Function|Flag is set to true if|
|-|-|-|
|`I`|Takes in a number in the range 0-65535 from the user and sets the bi-cell at the pointer to it.|-|
|`O`|Outputs the value of the bi-cell at the pointer as an unsigned integer.|-|
|`M`|Multiplies the bi-cell at the pointer with the storage cell|The value of the bi-cell at the pointer went over 65535|
|`N`|Divides the bi-cell at the pointer by the storage cell|-|
|`V`|Takes the square root of the bi-cell at the pointer.|-|

Analogically to normal arithmetic operations, the output is put into the bi-cell at the pointer. Division by 0 just like when dividing normal cells acts like division by 256.

You might be wondering about bi-cell equivalents of `+`, `-`, `=`, and `_`. Fear not because they can be easily implemented with what we've learned in the previous lesson.

```
i(+`(<+>)) #increment
d(-`(<->)) #decrement
a(=`(<+>)) #add
s(_`(<->)) #subtract
```

Now with bi-cell stuff out of the way, lets delve into bitwise operations:

|Command|Function|Flag is set to true if|
|-|-|-|
|`}`|Performs a right logical shift on the cell at the pointer.|The lost bit is a 1.|
|`{`|Performs a left logical shift on the cell at the pointer.|The lost bit is a 1.|
|`~`|Performs a bitwise NOT on the cell at the pointer.|-|
|<code>&#124;</code>|Performs a bitwise OR between the cell at the pointer and the storage cell.|-|
|`&`|Performs a bitwise AND between the cell at the pointer and the storage cell.|-|
|`^`|Performs a bitwise XOR between the cell at the pointer and the storage cell.|-|
|`Y`|Reverses the order of bits of the cell at the pointer.|-|

As with arithmetic, the output of the operations goes to the cell at the pointer.

Bonus command: 
|Command|Function|
|-|-|
|`?`|Sets the cell at the pointer to a random value in the range 0-255.|

EXERCISES:

1. Create a program that determines if the given year (0-65535) is a leap year by returning 1 if true and 0 if false. Leap years are years that are divisible by 4, but not 100, except when divisible by 400. HINT: since 400 (and likely N) is out of range of the storage cell, you can use division and multiplication by 20 (20^2=400) combined with subtraction to determine N modulo 400. 
2. Create functions `l`, `r`, and `y` that act like `{`, `}`, and `Y` respectively, but on bi-cells.
3. Create a program that determines if a given number (0-65535) is evil, returning 1 if true, and 0 if false. An evil number is a number whose bit representation has an even number of 1s. [Here's](https://oeis.org/A001969/b001969.txt) a list of the first 10000 evil numbers you can check against.
<details> 
  <summary>SOLUTIONS:</summary>

  1.
```
c(J$>>!<$>>!)        #copies first bi-cell (first and second cell) to second bi-cell (third and fourth cell)
s(J$>>_<$>>_`(<->))  #subtracts first bi-cell from the second
m(<$>|)              #ORs second cell of the bi-cell at the pointer with the first
>Ic>1\$<NMsm[0'X]    #divides and multiplies the second bi-cell by 4 to find the remainder by subtracting the original value. if nonzero print 0 and exit
c>S6=$<NMsm[0+'X]    #same but by 100. if nonzero print 1 and exit
c>1\+{{$<NNMMsm[0'X] #same but by 20 twice (20^2=400). if nonzero print 0 and exit
+'                   #print 1
```

  2.
```
l(<{>{`(<+>))
r(}<}`(>Y+Y<)>)
y(YS<YS>S)
```

  3. 
```
f(}`(>+<))>IS<^[f]>f>-$/'
```
</details>

[Lesson 3 <](https://github.com/Quadruplay/easyfuck/wiki/3:-Conditionals,-functions,-and-advanced-pointer-movement) [> Lesson 5](https://github.com/Quadruplay/easyfuck/wiki/5:-Advanced-I-O-and-Waiting)