Fiberized.IO library has been compiled and tested on following platforms:

* Ubuntu Linux 14.04 or newer
* Mac OS X 10.9.2 or newer
* FreeBSD 10 or newer

C++ compiler with decent C++11 support is required, currently Clang 3.5 and GCC 4.9 are working. A backport for older compilers is planned but not started.

Microsoft Windows is preliminarily supported, Fiberized.IO now builds with MinGW and Visual C++ 2014 RC, but not thoroughly tested.

To build Fiberized.IO, you'll need [CMake](http://www.cmake.org/), [Boost 1.57 or newer](http://www.boost.org/), ZLib, OpenSSL, Apache Thrift(optional).

NOTE: Fibers use `mmap(2)` to create stacks under *NIX platforms. You may need to adjust kernel parameter with `sysctl vm.max_map_count=NN`, where NN is a bigger number, if large amount of fibers need to be created. i.e. on most x86/x64 based Linux system, you can increase the value to 200000.