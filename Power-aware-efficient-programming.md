# Hands-on Lab on Energy/Power Aware-Programming

## Preliminaries: 

### Measuring Energy and Power on linux

To measure power, we are going to rely on the power hardware counters of an Intel Skylake processors and read them with the `perf` tool. Since these counters are overall and not per application, they require administration privileges and should be run with `sudo`:

    $ sudo -u root perf stat -a -e "power/energy-cores/" <cmd>

If you are not familiar with sudo, please take a look to its
[man](https://man7.org/linux/man-pages/man8/sudo.8.html) page. Also, before
continuing with the lab, please take a quick look to the man page of perf
[command](https://man7.org/linux/man-pages/man1/perf.1.html) and
[manual](https://perf.wiki.kernel.org/index.php/Main_Page).

Since the counters are not application specific, if several of you run at
experiment at the same time, the measured energy will correspond to the sum of
the energies of all the running experiments. To get accurate results, please
share a token on a chat, and you can perform the lab in couples.

### Compiling

Socarrat.unizar.es uses CentOS Linux release 7.4.1708 that has gcc version 4.8.5 as the default compiler. To compile with a never version, during all the lab, please use the [Developer Toolset 7](https://www.softwarecollections.org/en/scls/rhscl/devtoolset-7/) including gcc version 7.2.1, among other packages. To enable this toolset please type after entering your session:

    $ scl enable devtoolset-7 bash

### Building the examples

Once you are able to measure energy and power and to compile code, it is time to clone the repo and build the example programs. To do so, please login with your account into socarrat and run the following commands:

    $ scl enable devtoolset-7 bash # only if you haven't previously run it
    $ git clone git@github.com:universidad-zaragoza/designing-modern-processors.git
    $ cd designing-modern-processors
    $ mkdir build-release
    $ cd build-release
    $ cmake3 -DCMAKE_BUILD_TYPE=Release ../
    $ make -j$(nproc)

The repo uses cmake as build system that encourages to keep your binary files separated from the source code.

## Effect of Parallelism in Performance

The first experiment of the lab analyzes a simple code that approximates &pi; with a Taylor series.

The &pi; number represents the ratio of a circle's circumference to its
diameter, and its value was already approximated before the Common Era. The
ancient Greek Archimedes already devised a [&pi; approximation
algorithm](https://en.wikipedia.org/wiki/Approximations_of_%CF%80).

With a Taylor series, &pi; can be approximated as

<img src=figures/pi_taylor.png width=300 height=100>

The source code of the program is at ...



Measure the power with:

    $ perf stat -a -e power/energy-cores/ -r 5 ./pi_taylor_sequential 100000000
   
    perf stat -a -e power/energy-cores/ -r 7 ./pi_taylor_parallel 1000000000 4

## Effect of locality on power and energy Matrix Multiplication

### Self-assessment questions

* energy vs power
