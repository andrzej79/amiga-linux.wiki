1) download any kernel source you prefer (devel kernels could be a moving target, so i tend to prefer stable kernels)

devel: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
stable: https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git

2) get a cross-toolchain:

https://mirrors.edge.kernel.org/pub/tools/crosstool/

choose your target architecture (e.g. m68k in our case), and decompress the tarball in /opt/cross.
E.g.:
```bash
$ ls -la /opt/cross/gcc-13.1.0-nolibc/m68k-linux/
total 32
drwxr-xr-x 8 flag flag 4096 Jun  2  2023 .
drwxrwxr-x 3 flag flag 4096 Jun  5  2023 ..
drwxr-xr-x 2 flag flag 4096 Jun  2  2023 bin
drwxr-xr-x 2 flag flag 4096 Jun  2  2023 include
drwxr-xr-x 4 flag flag 4096 Jun  2  2023 lib
drwxr-xr-x 3 flag flag 4096 Jun  2  2023 libexec
drwxr-xr-x 4 flag flag 4096 Jun  2  2023 m68k-linux
drwxr-xr-x 4 flag flag 4096 Jun  2  2023 share
```
and add it to your PATH:

```bash
export PATH=$PATH:/opt/cross/gcc-13.1.0-nolibc/m68k-linux/bin
```

3) apply the Warp 1260 interrupt fix that i already posted upstream (i'm just waiting for the maintainer to push it to Linus):

https://lore.kernel.org/linux-m68k/aea77fa1-9369-40f2-be17-d76c6da499a3@gmail.com/T/#t

4) build the kernel

```
$ cd linux
$ make ARCH=m68k amiga_defconfig
[the generated .config is our kernel config]
$ make ARCH=m68k vmlinux
...
$ ls -la vmlinux
-rwxrwxr-x 1 flag flag 7314320 May 31 18:16 vmlinux
```

5) the bootloader: amiboot

i tried to rebuild amiboot from scratch (but i failed, and i still need to ping the author about it), so i'm using a binary version i found here:

https://archive.debian.org/debian/dists/potato/main/disks-m68k/current/amiga/amiboot-5.6

6) with the kernel and the bootloader, you can already run a first test:

[copy everything to your Amiga]
$ amiboot -k vmlinux

follow the on screen instruction, and your Amiga should boot into Linux - it will panic immediately after because you don't have a filesystem yet, but we know everything is good up to this point

7 - optional) hook up your Amiga to your pc using a full-duplex serial cable

this way you can redirect the text console to the serial via:

$ amiboot -k linux earlyprintk console=ttyS0,9600n8

on your pc start a serial program on the same serial line with a 96008N1 config.

8) the Linux filesystem

i like buildroot to create the root fs (and i keep it extremely barebone)

https://buildroot.org/

once you have downloaded it:
```
$ cd buildroot
$ make menuconfig
[select the m68k target architecture and leave everything else as it is]
$ make
```
after the build you should have:
```
$ ls -la output/images/rootfs.tar
-rw-r--r-- 1 flag flag 3676160 May 30 11:59 output/images/rootfs.tar
```
9) partition the CF card

you'll have to use hdtoolbox and punch some hex values in advanced mode - see point 3 in this guide: http://www.linux-m68k.org/debian-amiga.html

10) full multiuser boot

once you have partitioned your CF card, mkfs.ext4 the newly created Linux partition, and decompressed rootfs.tar to it, you can finally boot Linux in multiuser mode:

```
$ amiboot -k vmlinux root=/dev/sdaX where X is your partition number (e.g. 1)
```

The process is a bit painful, but once you figure out all the pieces, it makes sense - if you are stuck anywhere, shoot me an email, and we can figure out what is wrong.