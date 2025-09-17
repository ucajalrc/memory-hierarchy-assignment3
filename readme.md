# Assignment 3 – Memory Hierarchy Experiments (gem5)

This folder contains my work for **Assignment 3: Exploring Memory Hierarchy Design in gem5**.

## 📂 Folder Structure

* **results/** – Raw `stats.txt` files saved after each gem5 run.

  * `baseline_stats.txt` – default run with hello.
  * `bench_stats_l1_cache.txt` – larger L1 caches.
  * `bench_stats_l2_cache.txt` – L2 enabled.
  * `bench_stats_high_associativity.txt` – higher associativity.

* **screenshots/** – Console outputs and responses during each experiment.

  * Includes baseline run, cache variations, and corresponding stats views.

* **tables/** – Final summary tables.

  * `table.csv` – combined cache/TLB results in table form.


## 🔧 How to Reproduce

### 1. Build gem5 (if not already built)

```bash
scons build/X86/gem5.opt -j4
```

### 2. Run the hello binary

```bash
./build/X86/gem5.opt configs/deprecated/example/se.py \
  -c tests/test-progs/hello/bin/x86/linux/hello
```

### 3. Example cache experiments

* With L2:

```bash
./build/X86/gem5.opt configs/deprecated/example/se.py \
  --caches --l2cache \
  -c tests/test-progs/hello/bin/x86/linux/hello
```

* Larger L1 caches:

```bash
./build/X86/gem5.opt configs/deprecated/example/se.py \
  --caches --l2cache \
  --l1i_size=64kB --l1d_size=64kB --l2_size=256kB \
  -c tests/test-progs/hello/bin/x86/linux/hello
```

* Higher associativity:

```bash
./build/X86/gem5.opt configs/deprecated/example/se.py \
  --caches --l2cache \
  --l1i_assoc=4 --l1d_assoc=4 --l2_assoc=8 \
  -c tests/test-progs/hello/bin/x86/linux/hello
```

---

## 📊 Results Summary

* IPC and simSeconds remained nearly constant across all runs.
* Miss counts were very small, reflecting the tiny footprint of the `hello` workload.
* Cache parameter changes (size, associativity, line size) did not impact performance.
* TLB exploration showed no misses, as expected for a trivial program.

**Key takeaway:** Cache and TLB tuning only matter when workloads are large enough to stress the hierarchy. This exercise shows how gem5 exposes those knobs and provides a reproducible method to explore memory hierarchy behavior.
