# Rubik's Cube Solver

**An optimized 3×3 Rubik's Cube solver using C++17 and Korf's IDA\* algorithm.**

A high-performance virtual Rubik's Cube engine that explores efficient state representations, graph search algorithms, and heuristic optimization. The project combines object-oriented design, template-based programming, bit manipulation, and pattern databases to find optimal solutions while minimizing search overhead.

## Key Features

- **Three cube representations:** 3D array, 1D array, and optimized 64-bit bitboards.
- **Four search algorithms:** BFS, depth-limited DFS, IDDFS, and Korf's IDA*.
- **Optimal solving:** IDA* uses an admissible and consistent corner-pattern heuristic to find minimum-move solutions in the face-turn metric.
- **Pattern database:** Stores 88,179,840 corner states using compact 4-bit entries (~42 MiB).
- **Performance optimization:** Compile-time move dispatch, bitwise operations, and redundant-move pruning.
- **Command-line interface:** Supports custom scrambles, algorithm selection, cube models, and performance benchmarking.
- **Cross-model compatibility:** Every search algorithm works with all three cube representations.

## Technical Architecture

| Component | Implementation |
|---|---|
| Cube models | 3D array, 1D array, bitboard |
| Search algorithms | BFS, DFS, IDDFS, IDA* |
| Heuristic | Corner pattern database |
| State indexing | Lehmer code and base-3 orientation encoding |
| Optimization | Bit manipulation, templates, move pruning |
| Build system | Make and CMake |
| Testing | Framework-free C++ unit tests |

## Performance Benchmarks

The following results were measured on a single core with `-O3` optimization, using the same seven-move IDDFS benchmark.

| Cube representation | Moves/sec | Move + hash/sec | IDDFS runtime |
|---|---:|---:|---:|
| 3D array | 34M | 23M | 6.9 s |
| 1D array | 65M | 31M | 4.3 s |
| **Bitboard** | **251M** | **114M** | **1.5 s** |

The bitboard implementation achieves approximately **7.4× higher move throughput** and **4.6× faster IDDFS execution** than the 3D array implementation in this benchmark.

### IDA* Solver Results

| Scramble length | Solving time |
|---|---:|
| 11 moves | 0.15 s |
| 13 moves (three tested seeds) | 0.1–5.9 s |

The corner pattern database contains **88.18 million states** and was generated in approximately **4.2 seconds** on the benchmark machine. Actual runtimes vary with hardware and scramble complexity.

## Correctness and Validation

The project includes **234 validation checks** covering move consistency, inverse operations, cube-state equivalence across all three models, pattern database accuracy, and optimal solution lengths across BFS, IDDFS, and IDA*.

## Technologies and Concepts

`C++17` · `Object-Oriented Programming` · `Data Structures & Algorithms` · `Graph Search` · `Bit Manipulation` · `Heuristic Search` · `Template Metaprogramming` · `Performance Optimization`

## Future Enhancements

- Edge pattern databases for stronger heuristics.
- Kociemba's two-phase algorithm for fast near-optimal solving.
- Multithreaded IDA* search for improved scalability.
