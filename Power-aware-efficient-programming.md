# Exercises

## Preliminaries: 

cloning the repo and build 

    $ git clone git@github.com:universidad-zaragoza/designing-modern-processors.git
    $ cd designing-modern-processors
    $ mkdir build-release
    $ cd build-release
    $ cmake3 -DCMAKE_BUILD_TYPE=Release ../

### Measuring power on linux

To measure power, we are going to rely on the power hardware counters of an Intel Skylake processors and read them with the `perf` tool. Since these counters are overall and not per application, they require administration privileges:

    $ sudo -u root perf stat -a -e "power/energy-cores/" <cmd>

### Compiler

scl enable devtoolset-7 bash

Use your account to access to socarrat.unizar.es

## Effect of parallelism in performance

Familiary yourself with the code

Taylor series

Measure the power with:

    perf stat -a -e power/energy-cores/ -r 5 ./pi_taylor_sequential 100000000
   
    perf stat -a -e power/energy-cores/ -r 7 ./pi_taylor_parallel 1000000000 4

## Effect of locality on power and energy Matrix Multiplication

### Self-assessment questions

* energy vs power
