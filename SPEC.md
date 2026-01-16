# ising2d-metropolis  
*A minimal Rosetta-style benchmark project for comparing programming languages and ecosystems*

---

## Objective

Implement a **minimal, self-contained simulation of the 2D Ising model** on a square lattice using the **Metropolis Monte Carlo algorithm**.

This project is explicitly a **toy model** intended to:
- explore how different languages *feel* in practice,
- compare project structure, tooling, and deployment,
- allow light performance comparison,
- be completable in **one focused day**.

This is **not** a high-performance or research-grade implementation.

---

## Physical Model

- **Lattice**: 2D square lattice of size `L × L`
- **Spins**:  
  \( s_{i,j} \in \{-1, +1\} \)
- **Boundary conditions**: periodic
- **Hamiltonian**:

\[
H = -J \sum_{\langle i,j \rangle} s_i s_j
\]

- **Constants**:
  - \( J = 1 \)
  - \( k_B = 1 \)

---

## Algorithm

Use the **Metropolis Monte Carlo algorithm**:

1. Randomly select a lattice site
2. Propose flipping the spin
3. Compute the energy change \( \Delta E \)
4. Accept the flip if:
   - \( \Delta E \le 0 \), or
   - \( \exp(-\Delta E / T) > r \), where \( r \sim U(0,1) \)

---

## Simulation Parameters (Defaults)

These defaults must be implemented and used unless overridden via CLI arguments.

- **Lattice size**:  
  - `L = 32`
- **Monte Carlo sweeps**:
  - `n_thermalization = 500`
  - `n_measurement = 1000`
- **Sweep definition**:
  - 1 sweep = `L × L` attempted spin flips
- **Temperature sweep**:
  - From `T = 1.5` to `T = 3.5`
  - `n_T = 20` evenly spaced points

---

## Observables

For each temperature, compute:

### Magnetization per spin

\[
m = \frac{1}{L^2} \left| \sum s_{i,j} \right|
\]

### Energy per spin

\[
e = \frac{H}{L^2}
\]

- Use simple arithmetic means over measurement sweeps
- No error bars required

---

## Output Requirements

The program must produce:

### 1. CSV file

A CSV file with the following columns:

- `temperature`
- `mean_magnetization`
- `mean_energy`

### 2. Lattice snapshot

- One snapshot of the lattice configuration
- Taken at:
  - `T ≈ 2.2`
  - after thermalization
- Format may be:
  - text
  - image
  - ASCII visualization  
  (choose what is idiomatic for the language)

### 3. Plot

- A plot of:
  - **magnetization vs temperature**

---

## Performance Constraints

- Must run end-to-end in **< 30 seconds** on:
  - 2 CPU cores
  - 8 GB RAM
- **Single-threaded**
- **CPU-only**
- No GPU usage
- Avoid heavy external native dependencies unless standard for the ecosystem

---

## Implementation Constraints

- No cluster algorithms (e.g. Wolff, Swendsen–Wang)
- No parallel tempering
- No explicit SIMD or manual low-level optimizations
- Favor **clarity and idiomatic code** over maximal speed
- Use the language’s **standard tooling and ecosystem**

---

## Project Structure

Use idiomatic layout for the language, but the project must include:

- `README.md`
- Source code
- Dependency definition (e.g. `Project.toml`, `Cargo.toml`, `package.json`, etc.)
- Tests

---

## Command Line Interface

The program must support a CLI interface similar to:

```bash
ising2d --L 32 --seed 42 --output results.csv
```

CLI arguments may override defaults.

Minimum supported options:

lattice size L

random seed

output file path

Testing Requirements

Include at least one automated test, for example:

A fixed 2×2 or 4×4 lattice

Known spin configuration

Verify the computed total energy

The goal is correctness, not coverage.

README Requirements

The README.md must contain:

How to build

How to run

Expected runtime on a laptop

Short explanation of the Ising model and Metropolis algorithm

Notes on the language ecosystem

what felt easy

what felt awkward

how tooling and deployment felt

Explicit Non-Goals

The following are intentionally excluded:

High-performance tuning

Parallelism

Scientific publication accuracy

Advanced visualization

GUI

Long-running simulations

Definition of Done

The project is considered done when:

The program runs end-to-end

CSV output is produced

Plot is generated

Test(s) pass

README is complete

At this point, stop.
Do not refactor. Do not optimize. Commit and move on.

Intended Usage Pattern

This specification is designed to be fed verbatim to an LLM agent, e.g.:

“Implement this project in Julia, using idiomatic tooling.”

Repeat for other languages to compare:

implementation style

ecosystem friction

build & deployment experience

performance characteristics

End of specification.
