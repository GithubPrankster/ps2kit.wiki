_Welcome back, commander._

Make a folder for **GCC** like you did for **Binutils** and enter it. Yep, we configuring again!

`../gcc-x.y.z/configure --target=/place/where/binutils/went/to/but/so/wil/gcc --prefix=mips64r5900el-ps2-elf --disable-nls --disable-libada --disable-libssp --disable-libstdc++-v3 --disable-libquadmath --enable-languages=c --with-gnu-as --with-gnu-ld`

You can add *C++* to the enabled languages, but you would be missing the point. (looking at you rust)

Do as you did with **Binutils**! `make`! `make install-strip`! Check if everything works! It'll take longer as well since it's **GCC**.

Now, if you ignored my warning and added *C++*, we'll need to do one more thing. Our toolchain is bare. So bare in fact, the linker scripts won't do. You'll need to go into your toolchain folder, enter the prefix one, lib, ldscripts, and edit `elf32lr5900n32.x`. Yep, that ONE.

Find the `.text` section of the script, and append:
```
	__CTOR_LIST__ = .;
	___CTOR_LIST__ = .;
	LONG (((__CTOR_END__ - __CTOR_LIST__) / 4) - 2)
	KEEP (*(SORT (.ctors.*)))
	KEEP (*(.ctors))
	LONG (0x00000000)
	__CTOR_END__ = .;
	. = ALIGN (0x10);

	__DTOR_LIST__ = .;
	___DTOR_LIST__ = .;
	LONG (((__DTOR_END__ - __DTOR_LIST__) / 4) - 2)
	KEEP (*(SORT (.dtors.*)))
	KEEP (*(.dtors))
	LONG (0x00000000)
	__DTOR_END__ = .;
	. = ALIGN (0x10);
```

You'll need to use this linker script with `-T/where/the/stupid/linkerscript/is.x` when using `ld` for *C++*.

The bareness of our toolchain doesn't stop there! It doesn't include `crt0.o`!! It is required for C to setup properly in an architecture. Thankfully, through some digging, I managed to piece together a version you can find in the examples and library of `ps2kit`. Alongside that, the *Officialy Awesome ps2kit Makefile* will assist with building together correctly all that jazz.

Whew! Now that we're done with the necessary bureaucracy, we can start getting onto coding some stuff.