This page covers how to build and install Mess 2.0 on your system.

---

## Prerequisites

Mess 2.0 requires a C++17 compliant compiler and specific system utilities for thread pinning and hardware performance monitoring.

### Compiler

Mess 2.0 requires a valid **C++17 compliant compiler**.

- **Tested Compilers**:
  - **GCC 9+** (Recommended)
  - Intel OneAPI (ICX)
  - Clang 10+
  - AOCC (AMD Optimizing C/C++ Compiler)

**Installation (GCC):**

- Debian/Ubuntu: `sudo apt install build-essential`
- RHEL/CentOS: `sudo yum install gcc-c++`

To use a specific compiler, override the `CXX` variable during build:

```bash
make CXX=icpx
```

### Core Pinning & Memory Binding

Precise thread pinning and memory binding are essential for accurate memory benchmarking.

- **numactl**: **Required** for memory binding on NUMA systems.
  - Debian/Ubuntu: `sudo apt install numactl`
  - RHEL/CentOS: `sudo yum install numactl`
- **taskset**: **Preferred** for core pinning.
  - Usually pre-installed (part of `util-linux`).
  - If missing: `sudo apt install util-linux` (Debian/Ubuntu) or `sudo yum install util-linux` (RHEL/CentOS).

**Pinning Fallback Strategy:**
The system determines the best available tool for core pinning in the following order:

1.  `taskset`
2.  `MPI`
3.  `numactl`

_Note: If no pinning tool is detected, the benchmark will not run._

### Performance Profiling

Mess interfaces with hardware performance counters. Use the tool best suited for your environment.

| Tool            | Status    | Notes                                                                                           |
| :-------------- | :-------- | :---------------------------------------------------------------------------------------------- |
| **perf**        | Supported | **Recommended**. Low overhead.<br>`sudo apt install linux-tools-common linux-tools-$(uname -r)` |
| **likwid**      | Supported | Good for HBM/Uncore counters.                                                                   |
| **Intel PCM**   | WIP       | Intel Process Counter for CXL Monitor.                                                          |
| **Intel VTune** | Planned   |                                                                                                 |
| **PAPI**        | Planned   |                                                                                                 |

> If you would like support for other tools, please email: [mess@bsc.es](mailto:mess@bsc.es)

### Utilities

- **Python 3**: Required for the [[Plotter|Plotter-Parser]] visualization tools.

---

## Cloning the Repository

Clone with submodules (required):

```bash
git clone --recursive https://github.com/bsc-mem/Mess-2.0
cd Mess-2.0
```

If you forgot `--recursive`, initialize submodules manually:

```bash
git submodule update --init --recursive
```

---

## Compilation

Mess automatically detects your system architecture and configures itself accordingly.

### Build

```bash
make
```

### Install

This generates binaries in `build/bin/`:

- `mess` - The core benchmark ([[Mess Benchmark|Mess-Benchmark]])
- `mess-profiler` - Memory bandwidth profiler ([[Mess Profiler|Mess-Profiler]])
- `traffic_generator` - Standalone traffic generation tool ([[Traffic Generator|Traffic-Generator]])

### Add to PATH (Optional)

For convenient access, add the bin directory to your PATH:

```bash
export PATH=$PATH:$(pwd)/build/bin
```

To make this permanent, add the line to your shell configuration (`~/.bashrc` or `~/.zshrc`).

---

## System Configuration

### Performance Counter Access

The benchmark requires access to hardware performance counters. On Linux, you may need to adjust `perf_event_paranoid`:

```bash
# Check current setting
cat /proc/sys/kernel/perf_event_paranoid

# Allow access (temporary, resets on reboot)
echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid

# Or for permanent change, add to /etc/sysctl.conf:
# kernel.perf_event_paranoid = 0
```

**Values:**

- `3` = No access (most restrictive)
- `2` = User-space only, no kernel profiling
- `1` = Kernel profiling for root only
- `0` = Allow all users (recommended for Mess)
- `-1` = No restrictions

### Huge Pages (Recommended)

For more accurate measurements, enable huge pages:

```bash
# Allocate huge pages (temporary)
echo 1024 | sudo tee /proc/sys/vm/nr_hugepages

# Verify
cat /proc/meminfo | grep Huge
```

> **Note**: Even if Huge Pages are not enabled, **Mess automatically compensates for page walk latency** to ensure accuracy. For more details on why they are still recommended, see [[Huge memory pages|Huge-Memory-Pages]].

---

## Verification

After installation, verify everything works:

```bash
# Check version
./build/bin/mess --version

# Dry run to see system detection
./build/bin/mess --dry-run --verbose=2
```

<img src="uploads/dryrun.PNG" alt="Dry Run Output" width="500"/>

---

## Troubleshooting

See [[FAQ]] for common installation issues.

**Build errors?** Please report issues via:

- Email: [mess@bsc.es](mailto:mess@bsc.es?subject=[Mess2.0]%20Build%20Issue)
- GitHub: [Issues](https://github.com/bsc-mem/Mess-2.0/issues)
