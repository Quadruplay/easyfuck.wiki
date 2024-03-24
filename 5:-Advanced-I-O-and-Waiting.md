There are 2 ways to get your program to wait:

|Command|Function|
|-|-|
|`W`|Waits for the value of the cell at the pointer multiplied by 10 miliseconds.|
|`Q`|Waits for the input for the value of the cell at the pointer multiplied by 10 miliseconds. If no input is received, it defaults to 0.|

This is useful for making games with constant tick speed, but the problem with `Q` is after input is received, it stops waiting, which can lead to incosistent frame rate. That's where `Z` comes in, which can be used for primitive delta time measurements.

|Command|Function|
|-|-|
|`Z`|Sets the value of the bi-cell at the pointer to the number of seconds elapse since the start of the program.|

Now that we can keep a steady framerate while being able to receive input, it'd be nice to more easily control output. Fortunately there are 3 commands that can be used to better manipulate it.

|Command|Function|
|-|-|
|`R`|Clears the entire output.|
|`L`|Clears a single line of output.|
|`G`|Moves the cursor to X determined by the cell to the left of the pointer and Y determined by the cell at the pointer.|

Now only three commands remain, the most powerful output commands known to man, too powerful to be put in a single table as their behavior is so complex they each deserve a table of their own.

|Command|Function|
|-|-|
|`H`|Changes the character table used by `.`. Using `H` again changes it back.|

<details>
<summary>The table below provides more details:</summary>

| Value | Alt Character | Default Character | Value | Alt Character | Default Character | Value | Alt Character | Default Character | Value | Alt Character |  Default Character  |
|-------|-----------|-|-------|-----------|-|-------|-----------|-|-------|-----------|-|
| `0`   |   `─`     | `NUL` | `64` |    `▌`    | `@` | `128` |    `♕`    | `PAD` | `192` |    `ඞ`    | `À`
| `1`   |   `│`     | `SOH` | `65` |    `▍`    | `A` | `129` |    `♖`    | `HOP` | `193` |    `Α`    | `Á`
| `2`   |   `┌`     | `STX` | `66` |    `▎`    | `B` | `130` |    `♗`    | `BPH` | `194` |    `Β`    | `Â`
| `3`   |   `┐`     | `ETX` | `67` |    `▏`    | `C` | `131` |    `♘`    | `NBH` | `195` |    `Γ`    | `Ã`
| `4`   |   `└`     | `EOT` | `68` |    `▐`    | `D` | `132` |    `♙`    | `IND` | `196` |    `Δ`    | `Ä`
| `5`   |   `┘`     | `ENQ` | `69` |    `▕`    | `E` | `133` |    `♥`    | `NEL` | `197` |    `Ε`    | `Å`
| `6`   |   `├`     | `ACK` | `70` |    `▖`    | `F` | `134` |    `♦`    | `SSA` | `198` |    `Ζ`    | `Æ`
| `7`   |   `┤`     | `BEL` | `71` |    `▗`    | `G` | `135` |    `♣`    | `ESA` | `199` |    `Η`    | `Ç`
| `8`   |   `┬`     | `BS` | `72` |    `▘`    | `H` | `136` |    `♠`    | `HTS` | `200` |    `Θ`    | `È`
| `9`   |   `┴`     | `TAB` | `73` |    `▙`    | `I` | `137` |    `♩`    | `HTJ` | `201` |    `Ι`    | `É`
| `10`  |   `┼`     | `LF` | `74` |    `▚`    | `J` | `138` |    `♪`    | `LTS` | `202` |    `Κ`    | `Ê`
| `11`  |   `═`     | `VT` | `75` |    `▛`    | `K` | `139` |    `♫`    | `PLD` | `203` |    `Λ`    | `Ë`
| `12`  |   `║`     | `FF` | `76` |    `▜`    | `L` | `140` |    `♬`    | `PLU` | `204` |    `Μ`    | `Ì`
| `13`  |   `╒`     | `CR` | `77` |    `▝`    | `M` | `141` |    `♭`    | `RI` | `205` |    `Ν`    | `Í`
| `14`  |   `╓`     | `SO` | `78` |    `▞`    | `N` | `142` |    `♮`    | `SS2` | `206` |    `Ξ`    | `Î`
| `15`  |   `╔`     | `SI` | `79` |    `▟`    | `O` | `143` |    `♯`    | `SS3` | `207` |    `Ο`    | `Ï`
| `16`  |   `╕`     | `DLE` | `80` |    `░`    | `P` | `144` |    `♰`    | `DCS` | `208` |    `Π`    | `Ð`
| `17`  |   `╖`     | `DC1` | `81` |    `▒`    | `Q` | `145` |    `⚀`    | `PU1` | `209` |    `Ρ`    | `Ñ`
| `18`  |   `╗`     | `DC2` | `82` |    `▓`    | `R` | `146` |    `⚁`    | `PU2` | `210` |    `Σ`    | `Ò`
| `19`  |   `╘`     | `DC3` | `83` |    `■`    | `S` | `147` |    `⚂`    | `STS` | `211` |    `Τ`    | `Ó`
| `20`  |   `╙`     | `DC4` | `84` |    `□`    | `T` | `148` |    `⚃`    | `CCH` | `212` |    `Υ`    | `Ô`
| `21`  |   `╚`     | `NAK` | `85` |    `▢`    | `U` | `149` |    `⚄`    | `MW` | `213` |    `Φ`    | `Õ`
| `22`  |   `╛`     | `SYN` | `86` |    `▣`    | `V` | `150` |    `⚅`    | `SPA` | `214` |    `Χ`    | `Ö`
| `23`  |   `╜`     | `ETB` | `87` |    `▤`    | `W` | `151` |    `⚇`    | `EPA` | `215` |    `Ψ`    | `×`
| `24`  |   `╝`     | `CAN` | `88` |    `▥`    | `X` | `152` |    `⚉`    | `SOS` | `216` |    `Ω`    | `Ø`
| `25`  |   `╞`     | `EM` | `89` |    `▦`    | `Y` | `153` |    `⚚`    | `SGCI` | `217` |    `α`    | `Ù`
| `26`  |   `╟`     | `SUB` | `90` |    `▧`    | `Z` | `154` |    `⚠`    | `SCI` | `218` |    `β`    | `Ú`
| `27`  |   `╠`     | `ESC` | `91` |    `▨`    | `[` | `155` |    `⚲`    | `CSI` | `219` |    `γ`    | `Û`
| `28`  |   `╡`     | `FS` | `92` |    `▩`    | `\` | `156` |    `⚳`    | `ST` | `220` |    `δ`    | `Ü`
| `29`  |   `╢`     | `GS` | `93` |    `◀`    | `]` | `157` |    `⚴`    | `OSC` | `221` |    `ε`    | `Ý`
| `30`  |   `╣`     | `RS` | `94` |    `▲`    | `^` | `158` |    `⚵`    | `PM` | `222` |    `ζ`    | `Þ`
| `31`  |   `╤`     | `US` | `95` |    `▶`    | `_` | `159` |    `⚶`    | `APC` | `223` |    `η`    | `ß`
| `32`  |   `╥`     | `Space` | `96` |    `▼`    | `` ` `` | `160` |    `⚷`    | `NBSP` | `224` |    `θ`    | `à`
| `33`  |   `╦`     | `!` | `97` |    `◆`    | `a` | `161` |    `⚸`    | `¡` | `225` |    `ι`    | `á`
| `34`  |   `╧`     | `"` | `98` |    `▮`    | `b` | `162` |    `⚿`    | `¢` | `226` |    `κ`    | `â`
| `35`  |   `╨`     | `#` | `99` |    `▬`    | `c` | `163` |    `⛀`    | `£` | `227` |    `λ`    | `ã`
| `36`  |   `╩`     | `$` | `100`|    `●`    | `d` | `164` |    `⛁`    | `¤` | `228` |    `μ`    | `ä`
| `37`  |   `╪`     | `%` | `101`|    `☄`    | `e` | `165` |    `⛂`    | `¥` | `229` |    `ν`    | `å`
| `38`  |   `╫`     | `&` | `102`|    `★`    | `f` | `166` |    `⛃`    | `¦` | `230` |    `ξ`    | `æ`
| `39`  |   `╬`     | `'` | `103`|    `☆`    | `g` | `167` |    `⛆`    | `§` | `231` |    `ο`    | `ç`
| `40`  |   `╭`     | `(` | `104`|    `☐`    | `h` | `168` |    `⛇`    | `¨` | `232` |    `π`    | `è`
| `41`  |   `╮`     | `)` | `105`|    `☜`    | `i` | `169` |    `⛤`    | `©` | `233` |    `ρ`    | `é`
| `42`  |   `╯`     | `*` | `106`|    `☞`    | `j` | `170` |    `⛧`    | `ª` | `234` |    `ς`    | `ê`
| `43`  |   `╰`     | `+` | `107`|    `☢`    | `k` | `171` |    `⛭`    | `«` | `235` |    `σ`    | `ë`
| `44`  |   `╱`     | `,` | `108`|    `☣`    | `l` | `172` |    `𐕣`    | `¬` | `236` |    `τ`    | `ì`
| `45`  |   `╲`     | `-` | `109`|    `☤`    | `m` | `173` |    `⛉`    | ­`SHY` | `237` |    `υ`    | `í`
| `46`  |   `╳`     | `.` | `110`|    `☥`    | `n` | `174` |    `⛊`    | `®` | `238` |    `φ`    | `î`
| `47`  |   `╴`     | `/` | `111`|    `☭`    | `o` | `175` |    `🕭`    | `¯` | `239` |    `χ`    | `ï`
| `48`  |   `╵`     | `0` | `112`|    `☺`    | `p` | `176` |    `🕮`    | `°` | `240` |    `ψ`    | `ð`
| `49`  |   `╶`     | `1` | `113`|    `☻`    | `q` | `177` |    `🕱`    | `±` | `241` |    `ω`    | `ñ`
| `50`  |   `╷`     | `2` | `114`|    `☼`    | `r` | `178` |    `🕾`    | `²` | `242` |    `€`    | `ò`
| `51`  |   `▀`     | `3` | `115`|    `☉`    | `s` | `179` |    `🖂`    | `³` | `243` |    `𓁌`    | `ó`
| `52`  |   `▔`     | `4` | `116`|    `☽`    | `t` | `180` |    `🗲`   | `´` | `244` |    `𓃒`   | `ô`
| `53`  |   `▁`     | `5` | `117`|    `☾`    | `u` | `181` |    `⚐`   | `µ` | `245` |    `𓃗`   | `õ`
| `54`  |   `▂`     | `6` | `118`|    `☿`    | `v` | `182` |    `⚑`   | `¶` | `246` |    `𓃩`   | `ö`
| `55`  |   `▃`     | `7` | `119`|    `♀`    | `w` | `183` |    `🗿`   | `·` | `247` |    `𓅃`   | `÷`
| `56`  |   `▄`     | `8` | `120`|    `♁`    | `x` | `184` |    `⭠`   | `¸` | `248` |    `𓆈`   | `ø`
| `57`  |   `▅`     | `9` | `121`|    `♂`    | `y` | `185` |    `⭡`   | `¹` | `249` |    `𓆌`   | `ù`
| `58`  |   `▆`     | `:` | `122`|    `♃`    | `z` | `186` |    `⭢`   | `º` | `250` |    `𓆉`   | `ú`
| `59`  |   `▇`     | `;` | `123`|    `♄`    | `{` | `187` |    `⭣`   | `»` | `251` |    `𓆏`   | `û`
| `60`  |   `█`     | `<` | `124`|    `♅`    | <code>&#124;</code> | `188` |    `⭦`   | `¼` | `252` |    `𓆙`   | `ü`
| `61`  |   `▉`     | `=` | `125`|    `♆`    | `}` | `189` |    `⭧`   | `½` | `253` |    `𓆟`   | `ý`
| `62`  |   `▊`     | `>` | `126`|    `♇`    | `~` | `190` |    `⭨`   | `¾` | `254` |    `𓆤`   | `þ`
| `63`  |   `▋`     | `?` | `127`|    `♔`    | `DEL` | `191` |    `⭩`   | `¿` | `255` |    `𓆣`   | `ÿ`
</details>


|Command|Function|
|-|-|
|`K`|Changes the style of henceforth outputted characters depending of the value of the cell at the pointer. A cell set to 63 brings it back to default.|

<details>
<summary>The table below provides more details:</summary>

|Bit(s)|Function|
|-|-|
|`128`|Blinking: 1=ON, 0=OFF|
|`64`|Underlining: 1=ON, 0=OFF|
|`32`, `16`|Red: 11=192, 10=128, 01=64, 00=0|
|`8`, `4`|Green: 11=192, 10=128, 01=64, 00=0|
|`2`, `1`|Blue: 11=192, 10=128, 01=64, 00=0|
</details>

|Command|Function|
|-|-|
|`T`|Plays a tone determined by the cell at the pointer for the amount of time determined by multiplying the cell to the right by 10 miliseconds. Playing a tone does not halt the program so using `T>W` is necessary when waiting for the sound to stop is required.|

<details>
<summary>The table below provides more details:</summary>

|Bit(s)|Function|
|-|-|
|`128`, `64`|Wave: 11=triangle, 10=sawtooth, 01=square, 00=sine|
|`32`, `16`, `8`, `4`, `2`, `1`|Frequency: 100001=440Hz, incrementing/decrementing moves you by half a tone|
</details>

EXERCISES:

1. Create a program that takes in an integer (0-255) and rolls that many d6 dice. For every die rolled, print the correct character from the alt output table (characters 145-150). Afterwards, print the total sum.
2. Create a program that takes in two characters and prints a 32x16 rectangle (width x height) made up of the second character, with one of them randomly replaced by the first one.
3. Create a program that prints the pride flag using █ (character 60).
4. Create a program that plays twinkle twinkle little star.
<details> 
  <summary>SOLUTIONS:</summary>

  1.
```
[.0>]J              #print and reset initialized data
>1------.<          #print new line
"'>.0++++++>9+H     #put user input into cell 0, put 6 into cell 1 and storage, put 145 into cell 2, switch to game typeset
a(=`(<+>))          #define function a that adds storage to bi-cell at pointer
J[
    ->$>>?%$        #decrement cell 0 and generate random number 0-5
    <=._>+$>>       #print the correct die and increase random variable to 1-6
    a               #add rolled value to total sum
J]
1------H.           #print new line
>>>>>O              #print total sum
@Give number of dice:
```

  2.
```
a(<2$[-<.>]>)b(>>1>6\+<[-a>.<]),>,b?%}+<?%+>GJ.
```

  3. 
```
H1}}S4_>=+{>3a(KJbbb>H.H>)b(......)a==a=a1_a!-a4=}a
```

  4.
```
[T>W>]
@C?C?J?J?L?L?J~H?H?G?G?E?E?C~J?J?H?H?G?G?E~J?J?H?H?G?G?E~C?C?J?J?L?L?J~H?H?G?G?E?E?C~
```
</details>

[Lesson 4 <](https://github.com/Quadruplay/easyfuck/wiki/4:-Advanced-Arithmetic,-Bi%E2%80%90Cells-and-Bitwise-Operations)