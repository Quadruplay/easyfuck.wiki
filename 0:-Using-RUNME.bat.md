For working with the language it is best to use `RUNME.bat`. Upon successfully launching it, you will be greeted with this message:
```
What would you like to do?
[0] Exit
[1] Run
[2] Minify
[3] Compile
[4] Compress
[5] Decompress
Choose an option:
```
Let's go over them one by one to explain what they do.

0. This one simply exits the program.
1. This one runs the interpreter. It can run raw easyfuck files (`.ef`) and compressed ones (`.ef7`)
2. This is the minifier. It accepts only raw easyfuck files, from which it removes comments and useless whitespace and saves the edited file to `OLDNAME-minified.ef`
3. This is the compiler. It accepts both raw and compressed easyfuck files and compiles them to an `.exe` file.
4. This is the compressor. It accepts raw easyfuck files and returns compressed ones under the name `OLDNAME.ef7`. It has a built-in minifier, so minification isn't required. It also produces an `OLDNAME.txt` file which contains a markdown compatible version of the compressed file, as they often include weird characters that don't work well with markdown files.
5. This is the decompressor. It accepts compressed easyfuck files and return raw ones under the name `OLDNAME-decompressed.ef`.

[> Lesson 1](https://github.com/Quadruplay/easyfuck/wiki/1%3A-Basic-Commands-and-Memory-Structure)