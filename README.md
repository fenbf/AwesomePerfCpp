# AwesomePerfCpp

Talks, articles, books, libraries, and tools for measuring and improving C and
C++ performance.

Bartłomiej Filipek started this list in 2016 and still maintains it. He writes
about modern C++ and software development on the C++ Stories blog and in its
newsletter.
[GitHub profile](https://github.com/fenbf) · [C++ Stories](https://www.cppstories.com/)

## Contents

- [Getting Started](#getting-started)
- [Talks](#talks)
- [Articles](#articles)
  - [Measurement and profiling](#measurement-and-profiling)
  - [CPU architecture, caches, and data layout](#cpu-architecture-caches-and-data-layout)
  - [Modern C++ and allocation](#modern-c-and-allocation)
  - [Concurrency and low latency](#concurrency-and-low-latency)
  - [Compilers and vectorization](#compilers-and-vectorization)
  - [GPU and heterogeneous computing](#gpu-and-heterogeneous-computing)
- [Sites/Blogs](#sitesblogs)
- [Tools](#tools)
- [Libraries](#libraries)
- [Books](#books)
- [About](#about)
- [License](#license)

## Getting Started

1. Measure your program before changing it. See the
   [C++ Core Guidelines on performance](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-performance).
2. Watch Chandler Carruth show how the compiler and CPU affect small benchmarks in
   [Tuning C++: Benchmarks, and CPUs, and Compilers! Oh My!](https://www.youtube.com/watch?v=nXaxk27zwlk).
3. For an introduction to caches, watch Scott Meyers'
   [CPU Caches and Why You Care](https://www.youtube.com/watch?v=WDIkqP4JbkE).
   For more on how hardware affects algorithm design, read
   [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/).
4. Find the slow part with a [profiler](#tools). If you measure it separately,
   use the same kind of data the program normally handles. Save the inputs,
   build flags, and command so you can run the test again after a change.
   See [Google Benchmark](https://github.com/google/benchmark) and
   [How to microbenchmark](https://abseil.io/fast/75).
5. To practice finding bottlenecks, try the
   [Performance Ninja exercises](https://github.com/dendibakh/perf-ninja).

## Talks

Talks are grouped by conference year. When applying techniques from older
talks, check their assumptions about hardware and compiler behavior.

### 2026

- C++Now: Matt Godbolt, [Benchmarking: It's About Time](https://www.youtube.com/watch?v=EU_nQh8wg5A) - What clocks and timers actually measure in a benchmark.
- CppCon: Aryan Naraghi, [From 20 Nanoseconds to One: Optimizing Bishop, Rook, and Queen Move Generation in a Chess Engine](https://www.youtube.com/watch?v=i4XWhpoKPDs)
- CppCon: Andrew Drakeford, [Same Bits Without Losing MIPS: Reproducible Numerics at Full Hardware Speed](https://www.youtube.com/watch?v=-5yzXMyyV98)

### 2025

- CppCon: Vittorio Romeo, [More Speed & Simplicity: Practical Data-Oriented Design in C++](https://www.youtube.com/watch?v=SzjJfKHygaQ) - Designing around data layout and access patterns.
- CppCon: Grischa Hauser, [CTRACK: C++ Performance Tracking and Bottleneck Discovery](https://www.youtube.com/watch?v=en4OQvZePqg)
- CppCon: Hamish Morrison, [Building a High-Performance Binary Serialization Format with In-Place Modification](https://www.youtube.com/watch?v=pADE-7xfAH0)

### 2024

- CppCon: David Gross, [When Nanoseconds Matter: Ultrafast Trading Systems in C++](https://www.youtube.com/watch?v=sX2nF1fW7kI) - Data structures, communication, and design choices for low latency.
- CppCon: Olaf Krzikalla, [Vectorizing Computational Fluid Dynamics (CFD) Code in C++ Using std::simd](https://www.youtube.com/watch?v=r7T6JifMBkU)
- CppCon: Michael A. Maniscalco, [Work Contracts: Rethinking Task-Based Concurrency and Parallelism for Low-Latency C++](https://www.youtube.com/watch?v=oj-_vpZNMVw)

### 2023

- CppCon: Oleksandr Bacherikov, [Is C++23 std::mdspan a Zero-overhead Abstraction?](https://www.youtube.com/watch?v=9fRnSQkpNGg)
- CppCon: Shachar Shemesh, [Optimizing Away C++ Virtual Functions May Be Pointless](https://www.youtube.com/watch?v=i5MAXAxp_Tw)
- CppCon: Ollivier Roberge, [Can C++ Data-Oriented Design Be Improved?](https://www.youtube.com/watch?v=s3LvIWhBOtQ)

### 2022

- CppCon: Sergey Slotin, [Optimizing Binary Search](https://www.youtube.com/watch?v=1RIPMQQRBWk)
- CppCon: Parsa Amini, [Understanding Allocator Impact on Runtime Performance in C++](https://www.youtube.com/watch?v=Ctfbs6UVJ9Y)
- CppCon: Andrew Drakeford, [Fast C++ by Using SIMD Types with Generic Lambdas and Filters](https://www.youtube.com/watch?v=sQvlPHuE9KY)

### 2021

- CppCon: Fedor Pikus, [Branchless Programming in C++](https://www.youtube.com/watch?v=g-WPhYREFjk) - When removing branches helps, and when prediction or extra work changes the result.
- CppCon: Joel Falcou and Denis Yaroshevskiy, [SIMD in C++20: EVE of a New Era](https://www.youtube.com/watch?v=WZGNCPBMInI) - Vectorized C++ with the EVE library.
- CppCon: Michael Wong, Paul E. McKenney, and Maged Michael, [The Upcoming Concurrency TS Version 2 for Low-Latency and Lockless Synchronization](https://www.youtube.com/watch?v=ZrQ7dk5OXJU) - The proposal as it stood in 2021.

### 2020

- CppCon: Emery Berger, [Performance Matters](https://www.youtube.com/watch?v=koTf7u0v41o)
- CppCon: Bob Steagall, *Adventures in SIMD-Thinking* ([part 1](https://www.youtube.com/watch?v=qejTqnxQRcw), [part 2](https://www.youtube.com/watch?v=qXleSwCCEvY))
- CppCon: JF Bastien, [Just-in-Time Compilation](https://www.youtube.com/watch?v=tWvaSkgVPpA)

### 2019

- CppCon: Matt Kulukundis, [Abseil's Open Source Hashtables: 2 Years In](https://www.youtube.com/watch?v=JZE3_0qvrMg) - A follow-up to the 2017 hash table talk.
- CppCon: Samy Al Bahra and Paul Khuong, [Abusing Your Memory Model for Fun and Profit](https://www.youtube.com/watch?v=N07tM7xWF1U)
- CppCon: Matt Godbolt, [Path Tracing Three Ways: A Study of C++ Style](https://www.youtube.com/watch?v=HG6c4Kwbv4I)

### 2018

- CppCon: Fedor Pikus, [Design for Performance](https://www.youtube.com/watch?v=m25p3EtBua4)
- CppCon: Alan Talbot, [Moving Faster: Everyday Efficiency in Modern C++](https://www.youtube.com/watch?v=EovBkh9wDnM)
- C++Now: Malte Skarupke, [You Can Do Better than std::unordered_map: New Improvements to Hash Table Performance](https://www.youtube.com/watch?v=M2fKMP47slQ)

### 2017

- CppCon: Chandler Carruth, [Going Nowhere Faster](https://www.youtube.com/watch?v=2EWejmkKlxs)
- CppCon: Matt Kulukundis, [Designing a Fast, Efficient, Cache-Friendly Hash Table, Step by Step](https://www.youtube.com/watch?v=ncHmEUmJZf4)
- CppCon: Fedor Pikus, [C++ Atomics, from Basic to Advanced: What Do They Really Do?](https://www.youtube.com/watch?v=ZQFzMfHIxng)

### 2016

- ACCU: Andrei Alexandrescu, [Fastware](https://www.youtube.com/watch?v=AxnotgLql0k) - Making performance an explicit engineering concern.
- C++Now: Timur Doumler, [C++ Performance in Practice: Align, Vectorise, Cache, Jump!](https://www.youtube.com/watch?v=c-hZpChQKe0) ([slides](https://github.com/boostcon/cppnow_presentations_2016/blob/master/03_friday/cpp_performance_in_practice_align_vectorise_cache_jump.pdf)) - Connecting C++ code to hardware execution.
- C++Now: David Stone, [Exceptional Performance](https://www.youtube.com/watch?v=0_FQIDEf7_Q) - Exploring the performance implications of exceptions.
- C++Now: Jason Turner, [Practical Performance Practices](https://www.youtube.com/watch?v=lNnBExDoNSQ) - Examples shown alongside the generated code.
- CppCon: Timur Doumler, [Want fast C++? Know your hardware!](https://www.youtube.com/watch?v=BP6NxVxDQIs) - Hardware details that affect software design.
- CppCon: Jason Turner, [Practical Performance Practices](https://www.youtube.com/watch?v=uzF4u9KgUWI)
- CppCon: Chandler Carruth, [High Performance Code 201: Hybrid Data Structures](https://www.youtube.com/watch?v=vElZc6zSIXM) - Combining data structures to fit access patterns.
- CppCon: Paul McKenney, [Beyond the Issaquah Challenge: High-Performance Scalable Complex Updates](https://www.youtube.com/watch?v=qcD2Zj9GgI4) - Scalable concurrent updates.
- CppCon: D. Dechev and D. Zhang, [High Performance C++ Concurrent Transactional Data Structures](https://www.youtube.com/watch?v=uDNb8JL0vv8)
- CppCon: Matthew Bentley, [Colonies, performance and why you should care](https://www.youtube.com/watch?v=wBER1R8YyGY) - Container design and allocation tradeoffs.
- CppCon: Christiaan Pretorius, [Cache Optimized Hash Tables](https://www.youtube.com/watch?v=aXj_DsIx1xs) - Hash-table layout and cache behavior.
- CppCon: Tim Haines, [Improving Performance Through Compiler Switches](https://www.youtube.com/watch?v=w5Z4JlMJ1VQ) - How build flags affect performance. Results can vary with the compiler version.

### 2015

- code::dive: Andrei Alexandrescu, [Writing Fast Code I](https://www.youtube.com/watch?v=vrfYLlR8X8k) and [Writing Fast Code II](https://www.youtube.com/watch?v=9tvbz8CSI8M) ([archived slides](https://web.archive.org/web/20160414041329id_/http://codedive.pl/wp-content/uploads/2016/01/FastCode-handouts.pdf)) - A two-part workshop on reasoning about fast code.
- CppCon: Chandler Carruth, [Tuning C++: Benchmarks, and CPUs, and Compilers! Oh My!](https://www.youtube.com/watch?v=nXaxk27zwlk) - Constructing useful benchmarks and interpreting generated code.
- CppCon: Bryce Adelstein-Lelbach, [Benchmarking C++ Code](https://www.youtube.com/watch?v=zWxSZcpeS8Q) - Microbenchmarking.
- Meeting C++: Chandler Carruth, [Understanding Compiler Optimization](https://www.youtube.com/watch?v=FnGCDLhaxKU) - Understanding what optimizers can and cannot infer.

### 2014

- code::dive: Scott Meyers, [CPU Caches and Why You Care](https://www.youtube.com/watch?v=WDIkqP4JbkE) ([slides](https://www.aristeia.com/TalkNotes/codedive-CPUCachesHandouts.pdf)) - A practical introduction to cache-aware programming.
- CppCon: Andrei Alexandrescu, [Optimization Tips - Mo' Hustle Mo' Problems](https://www.youtube.com/watch?v=Qq_WaiwzOtI) - Measurement and concrete optimization experiments.
- CppCon: Mike Acton, [Data-Oriented Design and C++](https://www.youtube.com/watch?v=rX0ItVEVjHc) - Organizing data around the transformations a program performs.
- CppCon: Chandler Carruth, [Efficiency with Algorithms, Performance with Data Structures](https://www.youtube.com/watch?v=fHNmRkzxHWs) - Why algorithmic complexity alone is not enough.

### 2013

- Going Native: Andrei Alexandrescu, [Writing Quick Code in C++, Quickly](https://learn.microsoft.com/en-us/shows/goingnative-2013/writing-quick-code-in-cpp-quickly)
- Going Native: Stephan T. Lavavej, [rand() Considered Harmful](https://www.youtube.com/watch?v=LDPMpc-ENqY) - Random-number generation, quality, and implementation costs.
- Going Native: Sean Parent, [C++ Seasoning](https://www.youtube.com/watch?v=qH6sSOr-yk8) - Algorithms and design choices that improve everyday C++ code.

## Articles

Dated articles are listed newest first within each topic, by publication,
update, or edition year. Undated articles follow.

### Measurement and profiling

- [How to microbenchmark](https://abseil.io/fast/75), Chris Kennelly (2023, updated 2025) - Designing a benchmark around a production workload and interpreting its results.
- [Performance Hints](https://abseil.io/fast/hints.html), Jeff Dean and Sanjay Ghemawat (2023, updated 2025) - General principles and specific techniques for tuning a single binary, from estimation and measurement to memory layout, allocation, and synchronization.
- [Strobelight: A profiling service built on open source technology](https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/), Meta engineering (2025) - Production profiling, symbolization, and feedback-directed optimization at fleet scale.
- [Memory Profiling Part 1: Introduction](https://easyperf.net/blog/2024/02/12/Memory-Profiling-Part1), Denis Bakhvalov (2024) - A series on footprint, memory accesses, and hardware-level bottlenecks.
- [Micro benchmarking libraries for C++](https://www.cppstories.com/2016/01/micro-benchmarking-libraries-for-c/), Bartłomiej Filipek (2016) - Historical comparison of C++ microbenchmarking libraries. Check maintenance status before adopting a library.
- [gprof, Valgrind and gperftools: an evaluation of CPU profiling tools on Linux](https://web.archive.org/web/20180103184411/http://gernotklingler.com:80/blog/gprof-valgrind-gperftools-evaluation-tools-application-level-cpu-profiling-linux/), Gernot Klingler (2015, archived) - Historical comparison of profiler overhead and functionality.
- [How to start with Software Optimization](https://www.cppstories.com/2014/07/flexible-particle-system-how-to-start/), Bartłomiej Filipek (2014) - Establishing a baseline and profiling a particle system.
- [C++ timing strategies compared in Windows](https://baremetalcode.blogspot.com/2011/10/c-timing-strategies-compared-in-windows.html) (2011) - Timing experiments on older versions of Windows and hardware.
- [C++ Core Guidelines: Performance](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-performance) - Principles for measuring and improving performance without sacrificing correctness.
- [C++ Best Practices: Considering Performance](https://github.com/cpp-best-practices/cppbestpractices/blob/master/08-Considering_Performance.md) - Runtime and build performance guidance. Some examples use older tools.
- [ETW Central](https://randomascii.wordpress.com/2015/09/24/etw-central/), Bruce Dawson - Windows tracing examples and investigations.

### CPU architecture, caches, and data layout

- [Data Oriented Design by example](https://nikitablack.github.io/post/data_oriented_design_by_example/), Nikita Black (2017) - Comparing object-oriented and data-oriented layouts in a simulation.
- [Hash Functions all the way down](https://aras-p.info/blog/2016/08/02/Hash-Functions-all-the-way-down/) and [More Hash Function Tests](https://aras-p.info/blog/2016/08/09/More-Hash-Function-Tests/), Aras Pranckevičius (2016) - Workload-dependent hash-function experiments.
- [C++ benchmark: std::vector vs std::list vs std::deque](https://baptiste-wicht.com/posts/2012/12/cpp-benchmark-vector-list-deque.html), Baptiste Wicht (2012) - Historical measurements of three containers across different access patterns.
- [Why GNU grep is fast](https://lists.freebsd.org/pipermail/freebsd-current/2010-August/019310.html), Mike Haertel (2010) - Algorithm selection and reducing work in a production utility.
- [Why do CPUs have multiple cache levels?](https://fgiesen.wordpress.com/2016/08/07/why-do-cpus-have-multiple-cache-levels/), Fabian Giesen - Cache hierarchy, latency, and bandwidth.
- [Taking advantage of cache coherence in your programs](https://supercomputingblog.com/optimization/taking-advantage-of-cache-coherence-in-your-programs/) - Memory access experiments relevant to spatial locality and hardware cache coherence.
- [Gallery of Processor Cache Effects](https://igoro.com/archive/gallery-of-processor-cache-effects/), Igor Ostrovsky - C# examples illustrating hardware effects that also matter in C and C++.
- [How We Beat C++ STL Binary Search](https://web.archive.org/web/20170314110727/https://realm.io/news/how-we-beat-cpp-stl-binary-search/), Realm (archived) - Historical search case study. Access depends on archive availability.
- [Container Study](http://www.joshbarczak.com/blog/?p=525), Josh Barczak - Comparing container behavior under particular access patterns.
- [Associative-container performance tests](https://gcc.gnu.org/onlinedocs/libstdc++/manual/policy_based_data_structures_test.html), GCC libstdc++ - Older benchmarks comparing policy-based data structures.
- [The Performance API (PAPI)](https://icl.utk.edu/papi/) - Portable API for hardware performance counters. Available events vary by platform.
- [Roofline Performance Model](https://docs.nersc.gov/tools/performance/roofline/), NERSC - Relating arithmetic intensity to compute and memory-bandwidth limits.
- [Intel 64 and IA-32 Architectures Optimization Reference Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html) - Official optimization manuals for Intel microarchitectures.
- [That's Not Normal: the Performance of Odd Floats](https://randomascii.wordpress.com/2012/05/20/thats-not-normalthe-performance-of-odd-floats/), Bruce Dawson - Subnormal floating-point values and hardware-dependent slow paths.

### Modern C++ and allocation

- [C++26: Standard Library Hardening Experiments](https://www.cppstories.com/2026/hardening-experiments/), Bartłomiej Filipek (2026) - Measured costs of runtime checks under specific library settings and C++ versions.
- [Details of std::mdspan from C++23](https://www.cppstories.com/2025/cpp23_mdspan/), Bartłomiej Filipek (2025) - Non-owning multidimensional views, extents, and layout policies, with C++26 additions.
- [C++ String Conversion: Exploring std::from_chars in C++17 to C++26](https://www.cppstories.com/2018/12/fromchars/), Bartłomiej Filipek (updated 2024) - Non-allocating numeric conversion, benchmarks, and later standard changes.
- [Three Benchmarks of C++20 Ranges vs Standard Algorithms](https://www.cppstories.com/2022/ranges-perf/), Bartłomiej Filipek (2022) - Comparing composition, temporary objects, and build time on the tested implementations.
- [Number Parsing at a Gigabyte per Second](https://arxiv.org/abs/2101.11408), Daniel Lemire (2021) - How integer multiplication and precomputed tables speed up correctly rounded decimal-to-floating-point conversion.
- [Polymorphic Allocators, std::vector Growth and Hacking](https://www.cppstories.com/2020/06/pmr-hacking.html/), Bartłomiej Filipek (2020) - C++17 memory resources, allocation tracing, and container growth.
- [Three Optimization Tips for C++](https://engineering.fb.com/2013/03/15/developer-tools/three-optimization-tips-for-c/), Andrei Alexandrescu (2013) - Examples of reducing the work an algorithm does.

### Concurrency and low latency

- [Thread Count Scaling Part 1: Introduction](https://easyperf.net/blog/2024/05/10/Thread-Count-Scaling-Part1), Denis Bakhvalov (2024) - A series investigating scaling, SMT, and workload bottlenecks.
- [Optimizing a ring buffer for throughput](https://rigtorp.se/ringbuffer/), Erik Rigtorp (2021) - A measured single-producer/single-consumer queue case study with cache-coherence analysis.
- [Correctly implementing a spinlock in C++](https://rigtorp.se/spinlock/), Erik Rigtorp (2020) - Memory ordering and contention costs in a C++ spinlock implementation.
- [Guide into OpenMP: Easy multithreading programming for C++](https://bisqwit.iki.fi/story/howto/openmp/) - An introduction with examples written for older OpenMP versions.

### Compilers and vectorization

- [Loop Optimizations: taking matters into your hands](https://johnnysswlab.com/loop-optimizations-taking-matters-into-your-hands/), Ivica Bogosavljević (2021) - Worked examples of how function calls and pointer aliasing limit the optimizations a compiler can apply to a loop.
- [Clang: Profile Guided Optimization](https://clang.llvm.org/docs/UsersManual.html#profile-guided-optimization) - How to collect profiles through instrumentation or sampling. Use inputs that reflect how the program runs in practice.
- [ThinLTO](https://clang.llvm.org/docs/ThinLTO.html), Clang - Cross-module optimization with parallel and incremental compilation.
- [Auto-Vectorization in LLVM](https://llvm.org/docs/Vectorizers.html) - Loop and SLP vectorization, optimization remarks, and reasons vectorization can fail.

### GPU and heterogeneous computing

- [Kernel Fusion in NVIDIA CUDA: Optimizing Memory Traffic and Launch Overhead](https://developer.nvidia.com/blog/?p=119743), Daniel Rodriguez (2026) - CUDA C++ code and profiler traces show how fusing two kernels eliminates an intermediate array in `sum(abs(x))`.
- [oneAPI GPU Optimization Guide](https://www.intel.com/content/www/us/en/docs/oneapi/optimization-guide-gpu/2025-2/overview.html), Intel (2025 edition) - SYCL and OpenMP offload, work-group sizing, registers, and host/device coordination.
- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/), NVIDIA - Profiling, memory transfers, memory access, and kernel optimization.

## Sites/Blogs

- [Agner's CPU blog](https://www.agner.org/forum/) - Processor architecture and optimization discussions.
- [Agner Fog's Software optimization resources](https://www.agner.org/optimize/) - Manuals, instruction tables, and microarchitecture analysis.
- [C++ Stories](https://www.cppstories.com/) - Modern C++ examples and performance experiments.
- [Daniel Lemire's blog](https://lemire.me/blog/) - SIMD, parsing, algorithms, and measured performance experiments.
- [The Every Computer Performance Blog](https://rwwescott.wordpress.com/) - Capacity planning, modeling, and interpreting results.
- [Random ASCII](https://randomascii.wordpress.com/) - Windows profiling, correctness, and performance investigations.
- [The ryg blog](https://fgiesen.wordpress.com/) - Low-level programming, graphics, and hardware explanations.
- [The Supercomputing Blog](https://supercomputingblog.com/) - Historical optimization and parallel-programming articles.
- [Wojciech Muła's articles](http://0x80.pl/notesen.html) - SIMD, parsing, and performance experiments.

## Tools

Use a sampling profiler to identify CPU hotspots and an allocation tracer to
find where memory is allocated. Check platform support, availability, and
licensing in the tool's documentation.

### CPU profiling and tracing

- [AMD uProf](https://www.amd.com/en/developer/uprof.html) - CPU profiling and system analysis, including AMD hardware counters.
- [Compiler Explorer](https://godbolt.org/) - Optimized assembly inspection and compiler comparison. Use workload profiling to measure runtime impact.
- [gperftools](https://github.com/gperftools/gperftools) - CPU and heap profiling utilities, plus TCMalloc.
- [Intel VTune Profiler](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html) - CPU and GPU performance analysis. Hardware features vary by target.
- [Linux perf](https://perfwiki.github.io/main/tutorial/) - Sampling, hardware counters, call graphs, and annotation on Linux.
- [TAU Performance System](https://www.cs.uoregon.edu/research/tau/home.php) - Profiling and tracing parallel applications.
- [Tracy](https://github.com/wolfpld/tracy) - Instrumentation and sampling, CPU/GPU timelines, allocations, and lock analysis.
- [uops.info](https://uops.info/) - Measured x86 instruction latency, throughput, and port usage across microarchitectures.
- [Very Sleepy](https://github.com/VerySleepy/verysleepy) - A sampling CPU profiler for Windows.
- [Visual Studio CPU profiling](https://learn.microsoft.com/en-us/visualstudio/profiling/beginners-guide-to-performance-profiling) - Native-code CPU usage analysis in Visual Studio.
- [Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/) - Record and analyze ETW traces with Windows Performance Recorder and Analyzer.

### Memory and allocation analysis

- [Deleaker](https://www.softanics.com/deleaker) - Commercial Windows allocation and resource-leak analysis.
- [heaptrack](https://github.com/KDE/heaptrack) - Linux heap allocation tracing and analysis of allocation hotspots.
- [Valgrind](https://valgrind.org/) - Instrumentation suite including Cachegrind, Callgrind, and Massif. Simulation and instrumentation can add substantial overhead.
- [WonderLeak](https://www.relyze.com/wonderleak.html) - Windows heap and handle allocation profiling.

### GPU and parallel analysis

- [Intel Advisor](https://www.intel.com/content/www/us/en/developer/tools/oneapi/advisor.html) - Vectorization, threading, and offload analysis. Check toolchain support.
- [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) - CPU/GPU timelines and system-level analysis.
- [NVIDIA Nsight Compute](https://developer.nvidia.com/nsight-compute) - CUDA kernel profiling and hardware metrics.
- [Qualcomm Snapdragon Profiler](https://www.qualcomm.com/developer/software/snapdragon-profiler) - Profiling for supported Snapdragon devices and operating systems.

### Historical and specialized tools

- [AMD CodeXL](https://github.com/GPUOpen-Archive/CodeXL) - AMD archived the source in April 2020. For CPU profiling, see [AMD uProf](https://www.amd.com/en/developer/uprof.html). For GPU frame profiling, see [Radeon GPU Profiler](https://gpuopen.com/rgp/).
- [AQTime documentation](https://support.smartbear.com/aqtime/docs/) - Legacy native-code profiler. SmartBear [discontinued support and announced the end of access after June 30, 2026](https://support.smartbear.com/testcomplete/docs/other-tools/aqtime.html).
- [GlowCode](http://www.glowcode.com/summary1_gc.htm) - Windows profiling and leak detection. Check compiler and OS compatibility.
- [OProfile](http://oprofile.sourceforge.net/about/) - Historical Linux system profiler. Automated requests may encounter a bot challenge.
- [Oracle Developer Studio](https://www.oracle.com/application-development/technologies/developerstudio-features.html) - Specialized tooling including Performance Analyzer for supported Oracle platforms.
- [Proffy source](https://github.com/pauldoo/proffy) - Historical Windows native-code profiler.

## Libraries

### Benchmarking

If you're timing a function that processes a buffer, create the buffer before
you start the timer. Check that the compiler hasn't optimized away the work
you want to measure. Repeat the test, note whether the data is already in the
cache, and compare the results with what you see in the application.

- [Google Benchmark](https://github.com/google/benchmark) - Microbenchmark framework with repetitions, fixtures, counters, and optimization barriers.
- [Celero](https://github.com/DigitalInBlue/Celero) - Benchmark authoring with baseline comparisons.
- [Hayai](https://github.com/nickbruun/hayai) ([archived introduction](https://web.archive.org/web/20160308091453/https://bruun.co/2012/02/07/easy-cpp-benchmarking)) - Historical C++ microbenchmarking framework.
- [Nonius](https://github.com/libnonius/nonius) - Historical benchmarking framework with statistical analysis. The source repository remains available.

### Allocation, SIMD, and parallelism

- [fast_float](https://github.com/fastfloat/fast_float) - Numeric parsing with a `from_chars`-style interface and documented accuracy guarantees.
- [Highway](https://github.com/google/highway) - Portable SIMD intrinsics with multiple architectures and runtime target dispatch.
- [mimalloc](https://github.com/microsoft/mimalloc) - General-purpose allocator. Compare throughput and memory use in your application and check what it takes to adopt.
- [oneTBB](https://github.com/uxlfoundation/oneTBB) - Task-based parallelism, concurrent containers, and scalable allocation facilities.
- [simdjson](https://github.com/simdjson/simdjson) - SIMD JSON parser that selects an implementation at runtime. The project documents how it benchmarks parsing.
- [UltrafastSecp256k1](https://github.com/shrec/UltrafastSecp256k1) - High-performance `secp256k1` engine with CPU, CUDA, OpenCL, embedded, and WebAssembly targets, plus broad benchmarking and validation tooling.

## Books

- [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/), Sergey Slotin - Free online book on CPU architecture, caches, SIMD, and algorithm engineering. Some planned chapters are incomplete.
- [Performance Analysis and Tuning on Modern CPUs](https://github.com/dendibakh/perf-book), Denis Bakhvalov (second edition, 2024) - Free book and examples on hardware-aware measurement and tuning.
- [Optimizing software in C++](https://www.agner.org/optimize/optimizing_cpp.pdf), Agner Fog - Free optimization manual, maintained alongside the author's processor-specific references.
- [Optimizing C++, Wikibooks](https://en.wikibooks.org/wiki/Optimizing_C%2B%2B) - Community reference. Some chapters are more complete or up to date than others.
- [Systems Performance: Enterprise and the Cloud](https://www.brendangregg.com/systems-performance-2nd-edition-book.html), Brendan Gregg (second edition, 2020) - System-level methodology and Linux observability.
- *C++ Concurrency in Action*, second edition, Anthony Williams - C++ concurrency and the memory model.
- *Optimized C++: Proven Techniques for Heightened Performance*, Kurt Guntheroth - Practical C++ optimization and measurement.
- *Every Computer Performance Book*, Bob Wescott - Performance analysis, capacity planning, and presenting results.
- *Power and Performance: Software Analysis and Optimization*, Jim Kukunas - System-level analysis with a power/performance focus.
- *Video Game Optimization*, Eric Preisz - Historical game-development optimization practices.
- *The Software Optimization Cookbook: High Performance Recipes for IA-32 Platforms*, second edition - Older x86 reference. Check whether its advice applies to your CPU and compiler.
- [C++ Optimization Bibliography](https://oldhandsblog.blogspot.com/2016/09/c-optimization-bibliography.html), Kurt Guntheroth (2016) - Further historical reading.

## About

The collection was inspired by the [awesome](https://github.com/sindresorhus/awesome) lists.

Submit additions and corrections through a pull request. For new resources,
briefly explain what they cover and how they help readers working on C or C++
performance.
[Contribution guidelines](https://github.com/fenbf/AwesomePerfCpp/blob/master/CONTRIBUTING.md)

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
