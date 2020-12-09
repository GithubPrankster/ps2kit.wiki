First and foremost, know this process can only be realized in an *Unix-like* system. Use MinGW, Cygwin or similar for Winblows. You also require all the libraries needed for compiling **Binutils** and **GCC**. Chances are you already have them. If not, compiler errors or a trip to googol will assist.

With that out of the way, you'll need to download and unpack [Binutils](https://ftp.gnu.org/gnu/binutils/) and [GCC](https://ftp.gnu.org/gnu/gcc/). (I *beg* of you, get the latest ones.)

Unpack them in a nice little folder for convenience's sake. Now, make a folder for **Binutils**. Name it whatever, and go into it.
Then, you must run the `configure` for it. You'll need to get the right settings for it to work for PS2, so here they are.

`../binutils-x.y.z/configure --prefix=/place/where/binutils/shall/lie/ --target=mips64r5900el-ps2-elf --with-fpu=single --with-float=hard --disable-nls`

It's best you choose the prefix to be somewhere you and `configure` can safely access. Disabling NLS will result in no translated text output for the tools (only english) and faster build. Remove that if você gostaria de ser informado na sua língua.

After running that, `make`! Add `-jX` (where X is the number of cores on your toaster) to speed up the build. After that's done, run `make install-strip` to install the stuff into the target folder. Add `-jX` to speed that up too, why not champ. When it's all done, test the binaries out. If it's good, add the directory to your `PATH`! Go into your `.bashrc` or similar and add `export PATH=$PATH:/place/where/binutils/shall/lie/bin`. Reload your command line interface and run something like 
`mips64r5900el-ps2-elf-as` to be sure.

Congratulations! You can now assemble for the **MIPS R5900**, and even the *Emotion Engine*'s VU0 on Macro mode. Ain't that swell? But we still gotta get C working. Onto numbah 2.