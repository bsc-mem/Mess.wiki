The Mess 2.0 plotting utilities are Python scripts located in the `utils/` directory.

**Key Features:**

- **Data Aberration Correction**: Automatically cleans up noise and spikes in the raw measurements.
- **Data Parsing**: Converts the large set of raw `.txt` output files into concise **CSV** and **JSON** summaries.
- **Visualization**: Generates high-quality PDF and PNG plots of the bandwidth-latency curves.

---

## Setup

Create a virtual environment and install dependencies:

```bash
cd utils/
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## plotter.py

Generates memory bandwidth-latency curve visualizations and parsed data summaries (CSV/JSON/PDF/PNG) from Mess measurement results.

### Usage

```bash
python3 plotter.py [OPTIONS] <directory> [<directory2> ...]
```

**Features:**

- **Single Directory**: Plots the bandwidth-latency curves for a single benchmark run.
- **Multiple Directories**: Automatically overlays bandwidth-latency curves from multiple directories for easy comparison (e.g., comparing different machines or configurations).

### Options

| Option                       | Description                                                |
| ---------------------------- | ---------------------------------------------------------- |
| `--mode {perread,perkernel}` | Group bandwidth-latency curves by measured read ratio (default) or by kernel |
| `--step {1,2,4,5,10,50}`     | Plot bandwidth-latency curves in steps of N load ratios (default: 1)         |

### Examples

```bash
# Single directory
python3 plotter.py /path/to/measuring/multisequential

# Multiple directories (overlay comparison)
python3 plotter.py /path/to/system1 /path/to/system2

# Plot every 5th read ratio (less cluttered)
python3 plotter.py --step 5 /path/to/measuring/multisequential
```

### Output Files

Generated in `processed/` subdirectory:

| File                 | Description                       |
| -------------------- | --------------------------------- |
| `memory_curves.pdf`  | Vector plot (publication quality) |
| `memory_curves.png`  | Raster plot                       |
| `memory_curves.csv`  | Raw data in CSV format            |
| `memory_curves.json` | Compact JSON format               |

<img src="uploads/curves.png" alt="Bandwidth-Latency Curves" width="500"/>

---

## app_plotter.py

Overlays application profiler data (from [[Mess Profiler|Mess-Profiler]]) on top of memory bandwidth-latency curves. This visualizes where your application sits on the memory performance envelope.

### Usage

```bash
python3 app_plotter.py -c <curves_path> -p <profiler_output> [OPTIONS]
```

### Options

| Option           | Description                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| `-c, --curves`   | Path to measurement directory (with bw/lat subdirs) or `memory_curves.csv` ||
| `-p, --profiler` | Path to mess-profiler output CSV                                           |
| `-o, --output`   | Output PDF path (default: `app_on_curves.pdf` in profiler dir)             |
| `-n, --name`     | Application name for the plot title                                        |
| `--cmap`         | Colormap for bandwidth-latency curves (default: Blues)                                       |

### Examples

```bash
# Using measurement directory (recommended)
python3 app_plotter.py -c /path/to/measuring/multisequential -p profile.csv -n "My App"

# Using pre-generated CSV
python3 app_plotter.py -c /path/to/memory_curves.csv -p profile.csv

# Custom output location
python3 app_plotter.py -c /path/to/curves -p profile.csv -o results/app_plot.pdf
```

### How It Works

1. Loads bandwidth-latency curves from Mess measurement data
2. For each profiler sample, calculates read ratio from `ReadBytes / (ReadBytes + WriteBytes)`
3. Finds the bandwidth-latency curve with the closest read ratio
4. Interpolates latency from that curve at the sample's bandwidth
5. Plots application samples as black dots on top of the bandwidth-latency curves

### Output Files

| File                | Description                                                       |
| ------------------- | ----------------------------------------------------------------- |
| `app_on_curves.pdf` | Plot with application overlay                                     |
| `app_on_curves.png` | Raster version                                                    |
| `app_on_curves.csv` | Enriched data with calculated read ratios and estimated latencies |

<img src="uploads/application.png" alt="Application on Bandwidth-Latency Curves" width="500"/>

---

## parse_runtimes.py

Reads Mess run logs and summarizes total runtime, useful for comparing benchmark configurations.

### Usage

```bash
python3 parse_runtimes.py <log_file_or_directory>
```

---

## Workflow Example

Complete workflow from benchmark to visualization:

```bash
# 1. Run benchmark with profiling enabled
./build/bin/mess --profile

# 2. Generate bandwidth-latency curves plot
cd utils/
python3 plotter.py ../measuring/multisequential

# 3. Profile your application
cd ..
./build/bin/mess-profiler -s 100ms -o app_bw.csv ./my_application

# 4. Overlay application on curves
cd utils/
python3 app_plotter.py -c ../measuring/multisequential -p ../app_bw.csv -n "My Application"
```

---

## See Also

- [[Mess Benchmark|Mess-Benchmark]] - Running the benchmark
- [[Mess Profiler|Mess-Profiler]] - Profiling applications
- [[Understand output|Understand-Output]] - Output file formats
