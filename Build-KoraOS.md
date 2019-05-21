# Build the KoraOS distribution

 > _Writing in progress_

## Unpack sources

Clone all required submodules; mandatory are kernel and libc.
I strongly recommand utils, which contains basic unix commands.

You may choose your drivers packs (amongst: fs, pc, misc).


## Configure the toolchain

You must have i386-kora-gcc and co. in your path.
The best solution is to re-compile from scratch (see gcc-toolchain.md)
It's faster to download binaries but you might have some configuration issues.

## Run configure script

For all my C project, the configure script is not mandatory and will refused to run in the source folder. However it provide a widly shared interface to save some options which might be required by the Makefile.

This script is not build using autoconf or automake tools. The script only create a new Makefile that warp the default one with predefined variables. For this reason it only work if you build on another directory, which is adviced.


Exemple : `/path/to/sources/configure --target=i386-pc-kora --prefix=/path/to/toolchain`

 > Note that `prefix` is not used for `make install` as you obviously can't install the distribution. But is will serve in future to update automatically the toolchain headers and libraries.

## Update the toolchain

You might not want to rebuild gcc everytime, but any change on libc or kernel headers might require you to update the toolchain directories.

This part is not yet automatized by the scripts.
Run `make libc` and copy to the toolchain directory, the `libc.so`, `crt0.o`, replace all the include directory by the libc sources, and add the directory of kernel headers.


```
export IMGDIR=/path/to/build/directory
export HSTDIR=/path/to/toolchain/directory
export SRCDIR=/path/to/distrib/source/directory
export TARGET_ARCH='i386'

make libc
cp $IMGDIR/lib/libc.so $HSTDIR/lib/libc.so
cp $IMGDIR/lib/crt0.o $HSTDIR/lib/crt0.o
rm -rf $HSTDIR/usr/include
cp -r $SRCDIR/libs/libc/include $HSTDIR/usr/include
cp -r $SRCDIR/kernel/include/kernel $HSTDIR/usr/include/kernel
cp -r $SRCDIR/kernel/arch/$TARGET_ARCH/include/kernel/* $HSTDIR/usr/include/kernel/

```


## Make

If properly configured and the toolchain updated the `make` command will build alls and package the distribution image (on
pc it's an iso file).

To change the products available on the distribution you will need to change some setttings (not handy yet). This allow to change default drivers, commands, application or libraries...

