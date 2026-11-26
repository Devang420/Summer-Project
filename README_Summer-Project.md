# Optimizers for Variational Quantum Circuits

Summer research internship (June–July 2025) at IISER Pune, supervised by Prof. Sreejith G. J.

This project studies how classical optimizers behave when they train variational quantum circuits. I wrote the circuit simulation and most of the optimizers from scratch in NumPy. Then I used them to find low-energy states of Ising-type Hamiltonians. Throughout, I compared convergence, sensitivity to shot noise, and how performance scales with circuit depth and parameter count.

## What's in the repository

### 1. Optimizers, tested on classical functions first
Before the quantum problems, each optimizer was written and tested on standard 2D test functions, including noisy landscapes.

| Notebook | Method |
|---|---|
| `gradientdes.ipynb` | Gradient descent |
| `newtons.ipynb` | Newton's method |
| `BFGS.ipynb`, `LBFGS.ipynb` | Quasi-Newton (BFGS, limited-memory BFGS) |
| `ADAM.ipynb` | Adam |
| `SPSA.ipynb` | Simultaneous perturbation stochastic approximation (gradient-free, noise-robust) |
| `neldermead.ipynb` | Nelder–Mead simplex (gradient-free) |
| `powellsconjugatedirections.ipynb` | Powell's conjugate directions (gradient-free) |
| `funcplotter.ipynb`, `noise2.ipynb` | 3D plots of test landscapes, with and without added noise |

### 2. Variational circuits for Ising Hamiltonians
- **Simulator:** a NumPy statevector simulator built from RY rotations and CNOTs (Kronecker products), on 10–12 qubits.
- **Hamiltonians:** Ising-type, with Z and ZZ terms on chains and weighted graphs. The graphs are built and drawn with NetworkX.
- **Ansatz:** hardware-efficient layers of RY rotations. In the later notebooks the entangling CNOTs follow the edges of the Hamiltonian graph.
- **Cost evaluation:** two ways, the exact expectation value ⟨ψ(θ)|H|ψ(θ)⟩ and a finite-shot estimate from sampled bitstrings. Comparing them shows the effect of shot noise.
- **Optimizers:** my own implementations, compared against SciPy's `minimize` (BFGS, Nelder–Mead).

| Notebook | Content |
|---|---|
| `circuit.ipynb` | Single-layer ansatz on a 1D Ising chain (12 qubits); exact vs sampled energy |
| `circuit2.ipynb` | Multi-layer ansatz; Ising Hamiltonian on a graph |
| `circuit3.ipynb`, `circuitlayer2.ipynb`, `circuitlayer3.ipynb`, `circuitlayer4.ipynb`, `circuitlayer4-2.ipynb` | Graph-structured ansatz; scaling with the number of layers |
| `nmtest.ipynb` | Nelder–Mead on the variational problem |
| `overlap.ipynb` | Overlap of each layer's state with the final optimized state |
| `hamiltonian.ipynb` | Exact ground-state energy by sparse diagonalization (`scipy.sparse.linalg.eigsh`), used as the reference |

## Running the notebooks

```bash
pip install numpy scipy matplotlib networkx plotly jupyter
jupyter notebook
```

Each notebook runs on its own from top to bottom. In `gradientdes.ipynb`, change the test-function name in the last cell to switch functions.
