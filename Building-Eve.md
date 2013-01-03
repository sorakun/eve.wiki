This is how to build Eve from source code.

Eve requires the tcclib library, which is needed while compiling Eve, and tcc run time libary, needed by the compiler.
## First steps:
Download Eve source code:
Tiny C Compiler: Download the tiny C compiler source code from: [http://bellard.org/tcc/](http://bellard.org/tcc/)
(or directly this link: [http://download.savannah.nongnu.org/releases/tinycc/tcc-0.9.25.tar.bz2).](http://download.savannah.nongnu.org/releases/tinycc/tcc-0.9.25.tar.bz2).)
Of course, you need to extract them.
## Depending on your Operating system:
### On Windows:
Eve compiled using MinGW compiler ([http://www.mingw.org/](http://www.mingw.org/)
Also, make for Windows: [http://gnuwin32.sourceforge.net/packages/make.htm](http://gnuwin32.sourceforge.net/packages/make.htm) (direct download link: [http://gnuwin32.sourceforge.net/downlinks/make.php](http://gnuwin32.sourceforge.net/downlinks/make.php))
Extract the Tcc source code.
Go to Win32 directory, there is a file called "build-tcc.bat", simply run it (better run it in terminal).
This will create few directories and files including "libtcc" and "lib" directories. We only need these two. You can delete the rest.

Now copy all the files inside the "libtcc" directory to "Eve\bin\runtime_lib".
Open the Eve code blocks project, right click on the project -> Build Options -> Select Win_32bit -> Linker Settings -> Add; then select libtcc.a, which is created in the "libtcc" directory, in the previous steps.
![http://sorakun.legtux.org/sign/capt01.png](http://sorakun.legtux.org/sign/capt01.png)
(notice: screenshot made on Linux, but it's the same.)

Eve is ready, simple compile your project.

***
### On Linux:
On linux everything should be ready. The packages you need which should be already installed are gcc and cmake.
Now, in the tcc directory type:
```
$ make install
$ sudo make install
```
Eve is ready, just build the project using the code blocks project.

Notice: 
As far as i tried to build Eve on linux, the application crashes several times, due to something wrong within memory allocation use.