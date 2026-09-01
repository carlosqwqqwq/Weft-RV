# Weft-RV

Weft is a research compiler and numerical realization language for non-SIMT machines. Authors describe a deterministic logical program—values, hierarchy, finite-width encodings, lifetimes, and numerical structure—while the target compiler decides the RISC-V physical representation, memory form, schedule, resources, and local RVV/IME operations.

The compiler uses one main path:

```text
Weft Python DSL
  -> Canonical Kernel IR
  -> target-aware RISC-V Physical IR
  -> intrinsic C / typed local assembly
  -> system C compiler
```

The project is under active development. The current backend targets RV32/RV64 systems with the full RISC-V `V` extension and an explicitly configured positive VLEN.

## Build

Requirements:

- CMake 3.20 or newer
- a C++17 compiler
- LLVM and MLIR development packages (the current development environment uses LLVM/MLIR 20)
- Python 3 for the Weft frontend

```bash
cmake -S . -B build \
  -DLLVM_DIR=/path/to/llvm/lib/cmake/llvm \
  -DMLIR_DIR=/path/to/llvm/lib/cmake/mlir
cmake --build build --target weft-compile -j2
```

## Run an end-to-end example

The repro script emits Canonical Kernel IR from the Python DSL, lowers it to intrinsic C, copies the generated kernel and runtime to the selected RISC-V machine, compiles them there, and runs the numerical/performance check.

```bash
# SG2044, using SSH host alias `rvv`
./examples/run/weft-kernel.sh sg2044 gemm_f32 10

# K1/X60, using SSH host alias `k1`
./examples/run/weft-kernel.sh k1 gemm_f32 10
```

The scripts currently expect the target compiler paths and CPU affinity used by the project machines. See `examples/run/weft-kernel.sh` before adapting them to another host.

## Performance snapshot

The following single-thread results compare Weft with the bundled GGML baseline on the same machine, shape, phase, toolchain policy, and timing scope. Each result uses one warmup, 64 MiB cache eviction before every timed invocation, and the median of 10 wall-time measurements. Numerical results passed the recorded correctness checks.

| Kernel / phase | SG2044 (Weft / baseline) | Speedup | K1/X60 (Weft / baseline) | Speedup |
|---|---:|---:|---:|---:|
| TQ2_0 `mul_mat`, prefill | 20.286 / 6.983 GOP/s | **2.905x** | 6.539 / 4.979 GOP/s | **1.313x** |
| Q5_K `mul_mat`, prefill | 6.921 / 2.702 GOP/s | **2.561x** | 2.466 / 1.251 GOP/s | **1.972x** |

The complete current measurements and baseline provenance are in:

- `report/weft-kernel-performance.csv`
- `report/baseline/ggml-riscv-kernel-performance.csv`

Results are hardware- and configuration-specific; do not compare absolute throughput across SG2044 and K1/X60.

## License

MIT. See `LICENSE`.
