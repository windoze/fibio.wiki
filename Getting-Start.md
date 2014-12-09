Fiberized.IO library has been compiled and tested on following platforms:

* Ubuntu Linux 14.04 or newer
* Mac OS X 10.9.2 or newer
* FreeBSD 10 or newer

C++ compiler with decent C++11 support is required, currently Clang 3.5 and GCC 4.9 are working. A backport for older compilers is planned but not started.

Microsoft Windows platforms are *not* currently supported, but it's on the [TODO list](https://github.com/windoze/fibio/blob/master/TODO.md) and will be implemented as soon as I have access to a Windows machine. Visual C++ 2013 obviously doesn't work as it lacks of several important C++11 features, not sure about Visual C++ 2014 CTP.

To build Fiberized.IO, you'll need [CMake](http://www.cmake.org/), [Boost 1.57](http://www.boost.org/), ZLib, OpenSSL, Apache Thrift(optional).

NOTE: Fibers use `mmap(2)` to create stacks. You may need to adjust kernel parameter with `sysctl vm.max_map_count=NN`, where NN is a bigger number, if large amount of fibers need to be created. i.e. on most x86/x64 based Linux system, you can increase the value to 200000.