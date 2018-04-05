NS/OS uses GNU Make to build itself. The included make file is under the root directory of the project, but you might want to do more before actually typing "make".

## What's the first step before you "make"

You might found a file git-commit.sh along side with the Makefile. This is for use with the OS class to log development status and preventing cheating. You don't need it and it is safe to delete it. * DO REMEMBER TO REMOVE THE PART IN MAKEFILE CALLING IT *. Also there is a submit option in the Makefile, literally, submit the *lab*, which is also safe to be deleted.

These ugly things will be permanently deleted when the class ended.

## Building NS/OS

If you have done the step above, you can build NS/OS by typing "make" in there terminal and it will start building. As I mentioned in the [Home page](https://github.com/NSKernel/NSOS/wiki), there are some limitations that forced I using x86 only thus you have to install a 32-bit libc to build the OS. The preferred compiler is GCC and the preferred platform is a Linux system. You may install cross compilers on your system but it needs to be compatible with GCC and its LD must have `-melf_i386` option.

After building the system, you will find a disk image file named `os.img` which is a bootable disk image containing NS/OS. You may choose to burn it to a physical drive or just using a virtual machine and load the image.

## Quick build and run

In the Makefile there is an option called "run" which you may use it by typing "make run" in your terminal. The run option will first build NS/OS and then run it with QEMU. To use it, make sure you have QEMU simulating i386 architecture installed on your system and have direct access to it by typing `qemu-system-i386` in your terminal. The serial output is sent to stdio of your terminal and the QEMU window is the screen.