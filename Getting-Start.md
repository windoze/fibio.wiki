Fiberized.IO library has been compiled and tested on following platforms:

* Ubuntu Linux 13.10 with GCC 4.8.1
* Mac OS X 10.9.2 with Apple LLVM/Clang version 5.1 (based on LLVM 3.4svn)
* FreeBSD 10 with Clang 3.3

Microsoft Windows platforms are *not* currently supported, but it's on the [TODO list](https://github.com/windoze/fibio/blob/master/TODO.md) and will be implemented as soon as I have access to a Windows machine :-(

To build Fiberized.IO, you'll need [CMake](http://www.cmake.org/), [Boost 1.55](http://www.boost.org/), and a decent C++11 compiler.

NOTE: A fiber uses mmap to for its stack, with one additional guard page. You may need to adjust kernel parameter with `sysctl vm.max_map_count=NN`, where NN is a bigger number, if large amount of fibers need to be created. i.e. on most x86/x64 based Linux system, you can increase the value to 200000.