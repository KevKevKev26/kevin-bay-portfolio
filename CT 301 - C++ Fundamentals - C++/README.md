# Cellular Automata Engine & Simulation Shell (Conway's Game of Life)

A high-performance C++ implementation of Conway's Game of Life simulation, featuring customizable cell-state variations, cross-platform argument parsing layers, and an interactive inline diagnostic shell supporting live memory grid manipulation and transactional generation rollback mechanics.

---

## Core Engineering Achievements

### Interactive Diagnostic Shell & Generation Rollback
* Engineered a manual execution intercept layer (`on_pause`) that halts simulation loops at specified evaluation intervals, spinning up an interactive user shell pipeline.
* Developed an array-backed state history ring buffer that allows users to perform generation rollbacks (`r [count]`), reverting system states backward through the cache pipeline.
* Supports real-time memory adjustments via runtime stream commands, allowing direct runtime injection of live (`a`), dead (`d`), or decaying (`e`) cellular states at specific coordinate bounds.

### Cross-Platform Compilation & Conditional Preprocessing
* Solved environmental differences between POSIX/Unix systems and Windows native environments.
* Utilizes conditional preprocessor directives (`#ifndef _WIN32`) to implement a robust Unix native POSIX standard `getopt` CLI parser while cleanly falling back to a custom-engineered linear argument tokenizer on Windows environments.

### Modular Architecture & Custom State Extensions
* Decoupled system components into strict object-oriented layers: input deserialization (`FileParser`), core logic simulation matrices (`GameOfLife`), and the primary execution controller (`main`).
* Extended the classic 2-state binary logic matrix into an advanced three-state model featuring a custom cellular decay paradigm (`decay_char`) alongside optional coordinate wrap-around topology rules.

---

## Systems Concepts Demonstrated

* **Manual Memory Grid Tracking:** High-efficiency multi-dimensional mapping using raw arrays and vectorized states to track neighbor thresholds.
* **Stream Deserialization & Validation:** Implemented strict input file validation with granular bounds checking, string tokenization, and comprehensive format-exception handling.
* **Low-Level Native Commands:** Leveraged native POSIX execution integrations (`mkdir -p`) wrapped directly inside native C runtime system calls for dynamic output file directory allocation.

---

## Compilation & Usage Directions

### Build

Run the Makefile from the `src` directory, where its source-file paths resolve:

```bash
cd src
make -f ../Makefile
```

The Makefile invokes `g++` with `-Wall -g -std=c++11` and creates `src/GOLApp`. To remove build products, run `make -f ../Makefile clean` from `src`.

### Input Format

The first line contains the board height and width, followed by exactly that many rows of cells. By default, `1` is live and `0` is dead:

```text
5 5
00000
00100
00100
00100
00000
```

Save this example as `board.txt` in the directory from which you run the commands below. Each row must have exactly the declared width. Blank lines are ignored.

### Usage / CLI Flags

From `src`, run for 20 generations and print every second generation:

```bash
./GOLApp -f board.txt -g 20 -p 2
```

Enable the three-state decay variant with `-s`, or wrap board edges with `-w`:

```bash
./GOLApp -f board.txt -g 20 -s
./GOLApp -f board.txt -g 20 -w
```

`-s` and `-w` are mutually exclusive. To pause every five generations and keep up to 100 saved states:

```bash
./GOLApp -f board.txt -g 20 -x 5 -r 100
```

At the pause prompt, use `r 2` to roll back two saved generations, `a 1 2` to make row 1, column 2 live, `d 1 2` to make it dead, or `e 1 2` to set it to the decay state. Coordinates are zero-based; `x` resumes the simulation. The rollback buffer limits how far back you can go. The generation count controls simulation steps, including steps taken after a rollback.

Other options are `-a`, `-d`, and `-e` to set distinct live, dead, and decay display characters, and `-o` to write board output to a file. The input board must use the selected live and dead characters.
