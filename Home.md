<p align="center" style="text-align: center;">
  <img src="uploads/512_mess_white.png" alt="Mess Benchmark" width="180" style="margin: 0 auto;"/>
</p>

<h1 align="center">Mess Benchmark</h1>

<p align="center">
  <strong>A Multiplatform Benchmark for Memory System Characterization</strong>
</p>

<p align="center">
  <a href="https://mess.bsc.es">Website</a> &nbsp;|&nbsp;
  <a href="https://github.com/bsc-mem/Mess">GitHub</a> &nbsp;|&nbsp;
  <a href="https://arxiv.org/pdf/2405.10170">Paper</a>
</p>

---

## Motivation

Traditional memory benchmarks report isolated metrics such as peak bandwidth or idle latency, which often fail to capture how memory systems behave under realistic workloads. **Mess** (Memory Stress) addresses this limitation by characterizing memory performance through **bandwidth-latency curves** that cover the full range of memory traffic intensity, from unloaded to fully saturated.

This approach reveals critical insights:

- Memory writes degrade performance significantly compared to reads
- Systems typically saturate at 70-90% of theoretical maximum bandwidth
- Latency ranges from 85-130ns when idle to 200-600ns+ under saturation

Mess provides a holistic, close-to-hardware view of memory system behavior, enabling researchers and engineers to understand real-world performance characteristics that standard benchmarks miss.

> **MICRO 2024 Best Paper Runner-Up**: The Mess methodology was published at the 57th IEEE/ACM International Symposium on Microarchitecture.

For a detailed explanation of the benchmark methodology, see the [Memory BSC Tools page](https://memory.bsc.es/tools/mess-benchmark).

---

## Tools Included

Mess provides an integrated workflow for memory system characterization, from benchmarking to application profiling:

**Start with the [[Mess benchmark|Mess-Benchmark]]** to characterize your memory system. The benchmark generates bandwidth-latency curves that reveal how your system behaves under varying load—from idle to fully saturated. These curves are immediately useful for comparing different systems, analyzing different read/write ratios, and understanding memory behavior across the full traffic intensity spectrum.

**Use the [[graphical interface|Graphic-Interface]]** to install or connect an existing Mess checkout, check whether the system is ready, run full or quick measurements, and review saved results without using command-line options directly.

**To overlay your applications** onto these curves, you need consistent performance counter measurements. The [[Mess profiler|Mess-Profiler]] automates this by detecting available counters and running profiling tools like `perf`, `likwid`, `vtune`, or others with the correct configuration—ensuring your application measurements align with the benchmark data.

**Finally, visualize everything** with the [[Plotter-parser|Plotter-Parser]]. This tool generates publication-quality plots as well as CSV and JSON files containing the parsed bandwidth-latency curves, making it easy to identify memory bottlenecks and compare system configurations.

**Behind the scenes**, all measurements use the [[Traffic generator|Traffic-Generator]]—the same low-level engine that generates precise memory traffic patterns at the assembly level. You can also use this component independently for custom microbenchmarks or specialized testing scenarios.

---

## Learning Resources

- **Tutorials and Slides**: [mess.bsc.es/tutorials](https://mess.bsc.es/tutorials)
- **Detailed Methodology**: [memory.bsc.es/tools/mess-benchmark](https://memory.bsc.es/tools/mess-benchmark)

---

## Wiki Contents

### Getting Started

- [[Installation|Installation]] - Build and install Mess on your system
- [[FAQ|FAQ]] - Common issues and troubleshooting

### User Manual

- [[Mess Benchmark|Mess-Benchmark]] - Running the core benchmark
- [[Graphical interface|Graphic-Interface]] - Running Mess through the desktop application
- [[Mess profiler|Mess-Profiler]] - Profiling application memory bandwidth
- [[Plotter-parser|Plotter-Parser]] - Visualizing measurement results
- [[Traffic generator|Traffic-Generator]] - The internal engine for precise memory traffic generation

### Running Configurations

These pages guide you through practical workflows for running Mess and analyzing results:

- [[Understanding CLI arguments|Understanding-CLI-Arguments]] - Experimenting with flags, cores, and NUMA binding
- [[Iterative debugging|Iterative-Debugging]] - Step-by-step validation workflow
- [[Adaptive pause discovery|Adaptive-Curve-Guided-Pause-Discovery]] - Automatic curve-guided pause selection

### Benchmark Internals

- [[Understand output|Understand-Output]] - Output file formats and interpretation
- [[Huge memory pages|Huge-Memory-Pages]] - TLB optimization and huge page usage
- [[Temporal vs Non-Temporal stores|Temporal-vs-Non-Temporal-Stores]] - Non-temporal store behavior
- [[Load-store vs Read-write|Load-Store-vs-Read-Write]] - CPU operations vs memory controller traffic
- [[Traffic generator setup|Traffic-Generator-Setup]] - Configuring the traffic generation kernel
- [[Instruction sampling|Instruction-Sampling]] - PEBS/SPE latency sampling from traffic-generator loads

### Development

- [[Architecture support|Architecture-Support]] - Adding support for new systems
- [[Changelog|Changelog]] - Release history (see [CHANGELOG.md](../../../CHANGELOG.md))

---

## Acknowledgements

Mess is developed by the **[Memory Systems Team](https://memory.bsc.es)** at the Barcelona Supercomputing Center (BSC), focused on the design and evaluation of next-generation memory architectures for HPC and AI.

### Contributors

| | |
|:---:|:---:|
| **Victor Xirau Guardans**<br>Main Mess 2.0 developer<br>[victor.xirau@bsc.es](mailto:victor.xirau@bsc.es) | **Pouya Esmaili Dokht**<br>Mess Paper author<br>[pouya.esmaili@bsc.es](mailto:pouya.esmaili@bsc.es) |

### Citation

If you use Mess in your research, please cite:

```bibtex
@inproceedings{esmaili2024mess,
  title     = {A Mess of Memory System Benchmarking, Simulation and Application Profiling},
  author    = {Esmaili-Dokht, Pouya and Sgherzi, Francesco and Girelli, Valeria Soldera
               and Boixaderas, Isaac and Carmin, Mariana and Monemi, Alireza
               and Armejach, Adria and Mercadal, Estanislao and Llort, German
               and Radojkovi{\'c}, Petar and Moreto, Miquel and Gim{\'e}nez, Judit
               and Martorell, Xavier and Ayguad{\'e}, Eduard and Labarta, Jesus
               and Confalonieri, Emanuele and Dubey, Rishabh and Adlard, Joshua},
  booktitle = {Proceedings of the 57th IEEE/ACM International Symposium on Microarchitecture (MICRO)},
  pages     = {136--152},
  year      = {2024},
  publisher = {IEEE}
}
```

### Contact

- **Email**: [mess@bsc.es](mailto:mess@bsc.es?subject=[Mess]%20Request)
- **Issues**: [GitHub Issues](https://github.com/bsc-mem/Mess/issues)

If you need documentation on a specific aspect of the Mess Benchmark that is not currently covered in this wiki, please reach out via email. We are happy to expand the documentation based on user needs.

---

## References

1. **[Mess Benchmark](https://github.com/bsc-mem/Mess-benchmark)** - The original implementation of the Mess benchmark.
2. **[Mess Simulator](https://github.com/bsc-mem/Mess-simulator)** - Analytical memory model using bandwidth-latency curves.
3. **[Mess-Paraver](https://github.com/bsc-mem/Mess-Paraver)** - Integration with Paraver for visualization.
4. **[Mess Paper](https://mess.bsc.es)** - Esmaili-Dokht, P., Sgherzi, F., Girelli, V. S., Boixaderas, I., Carmin, M., Monemi, A., Armejach, A., Mercadal, E., Llort, G., Radojković, P., Moreto, M., Giménez, J., Martorell, X., Ayguadé, E., Labarta, J., Confalonieri, E., Dubey, R., & Adlard, J. (2024). A mess of memory system benchmarking, simulation and application profiling. In _Proceedings of the 57th IEEE/ACM International Symposium on Microarchitecture_ (MICRO) (pp. 136-152). IEEE.

---

<p align="center">
  <sub>Mess Benchmark is released under the BSD 3-Clause License</sub>
</p>
