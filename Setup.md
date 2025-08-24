# Setting Up Your Program
To start programming in StrC (String Cheese Lang), you want to first compile the source code. Make sure you have a bin folder created as the ```Makefile``` will not work without one. Ensure that you have a version of ```gcc/g++```that supports C++20 and higher. Ensure that ```Make``` is also installed. After you have compiled the program, copy the ```bin``` directory and add it to ```Path``` in your <b>```Environment Variables```</b>. After you have done this, you should be able to run any StrC program you like, ensure that the file extension is ```.strc```, otherwise the program will not recognize the file type and close the interpreter.

# MSYS2
If you need gcc/g++ and make, I recommend <a href="https://www.msys2.org/" target="_blank">MSYS2</a>.
These to commands should allow you to install what you need:

<b>GCC/G++:</b>
```bash
$ pacman -S mingw-w64-ucrt-x86_64-gcc
``` 
<b>Make</b>
```bash
$ pacman -S make
```

Now, you have to add these to your ```Path``` in your <b>```Environment Variables```</b>. The path for gcc/g++ will be something like ```"Your Drive:\msys64\ucrt64\bin"```. The path for Make will be more like ```"Your Drive:\msys64\usr\bin"```. Add these two directories to your Path.

# Running A Script
To run a script it's as simple as calling ```strc your_file_path.strc``` in your terminal of choice.