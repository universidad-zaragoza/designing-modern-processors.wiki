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

The C++ source code of the program is located in the pi-taylor directory of this repository and is named [pi_taylor_parallel.cc](https://github.com/universidad-zaragoza/designing-modern-processors/blob/main/pi-taylor/pi_taylor_parallel.cc).

Within the source code, the `pi_taylor_chunk` functions computes and accumulates a chunk of steps from the approximation, so multiple threads can share the work because the steps and independent among them.

```C++
void
pi_taylor_chunk(std::vector<my_float> &output,
        size_t thread_id, size_t start_step, size_t stop_step)
{

    my_float acc = 0.0f;
    int sign = start_step & 0x1 ? -1 : 1;

    for (size_t i = start_step; i < stop_step; ++i) {
        my_float divider = 2.0f * i + 1.0f;
        acc += static_cast<my_float>(sign) / divider;
        sign = -sign;
    }
    output[thread_id] = acc;
}
```

Then, the main program launches a number of threads, waits for their completion, and perform the final addition and division to estimate &pi;.

```C++
    thread_vector.reserve(threads);
    for(size_t i = 0; i < threads; ++i) {
        auto begin = i * steps_per_thread;
        auto end = std::min(begin + steps_per_thread, steps);
        thread_vector.push_back(std::thread(save_times, begin, end, i));
    }

    for(auto &t: thread_vector) {
        t.join();
    }

    my_float pi = 4.0L * std::accumulate(partial_results.begin(),
        partial_results.end(), 0.0L);
```

Do not hesitate to ask about the code if you have any question.

Inside your `build-release/pi-taylor` directory, there should be a `pi_taylor_parallel` binary. Two arguments control its execution, the number of steps and the number of threads. During the lab, the number of steps can be set to 100000000 to run the program just long enough.

First, please run the program with perf (the -r 5 argument repeats the experiment 5 times) and a single thread.

    $ sudo -u root perf stat -a -e power/energy-cores/ -r 5 ./pi_taylor_parallel 100000000 1

Then, run the program with 2, 4, 8 and 16 threads, and plot the results with the number of threads in the X axe and the execution time and
total energy in the Y axe. You can use an online service such as [colab](https://colab.research.google.com/), [jupyter](https://jupyter.org/try), or your favorite spreadsheet.

### Questions

1. Are total energy and execution time correlated?
1. Does average power increases with higher number of threads? Why?
1. Is the total amount of work done very similar between runs with different number of threads? If yes, why energy changes between runs?



## Effect of locality on power and energy Matrix Multiplication

### Self-assessment questions

* energy vs power
