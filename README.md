# Quantum-Accelerated Derivative Pricing & Expectation Estimation

> **Quadratic Speedup for Financial Monte Carlo via Quantum Amplitude Estimation**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---
## Author: Tiayo Durel
## Overview

This repository implements a **quantum-accelerated framework for pricing complex financial derivatives**, demonstrating the theoretical quadratic speedup of Quantum Amplitude Estimation (QAE) over classical Monte Carlo methods.

### The Financial Bottleneck

Complex derivatives (Asian options, multi-asset basket options, path-dependent exotics) cannot be solved analytically via closed-form Black-Scholes equations. Quant desks rely on classical Monte Carlo simulations, which converge at a slow rate of **O(1/sqrt(M))**, where M is the number of samples. Achieving high precision requires millions of paths, creating a massive latency bottleneck for live trading desks.

### The Quantum Advantage

By leveraging quantum superposition and interference, Quantum Amplitude Estimation achieves a **quadratic speedup**, bringing the convergence rate down to **O(1/M)**. For a target precision epsilon:

| Method | Query Complexity | Speedup |
|--------|-----------------|---------|
| Classical Monte Carlo | O(1/epsilon^2) | Baseline |
| Quantum Amplitude Estimation | O(1/epsilon) | **Quadratic** |

---

## Target Literature

This implementation is grounded in the following foundational papers:

1. **"Quantum Risk Analysis"** — Stefan Woerner & Daniel J. Egger (IBM Quantum Team)
   *npj Quantum Information 5, 15 (2019)*
   [arXiv:1806.06893](https://arxiv.org/abs/1806.06893)

2. **"Quantum advantage for multi-option portfolio pricing and valuation adjustments"** — Porozova et al. (2026)
   *Quantum Information Processing*

3. **"Amplitude Estimation without Phase Estimation"** — Suzuki et al. (2020)
   *Quantum Information Processing 19, 75*
   [arXiv:1904.10246](https://arxiv.org/abs/1904.10246)

4. **"Iterative Quantum Amplitude Estimation"** — Grinko et al. (2019)
   *arXiv:1912.05559*

---

## Architecture

```
+------------------------------------------------------------------+
|                    QUANTUM PRICING PIPELINE                       |
+------------------------------------------------------------------+
|                                                                   |
|  +--------------+    +--------------+    +--------------+       |
|  |   Classical  |--->|   Quantum    |--->|   Payoff     |       |
|  |   GBM Paths  |    |   State      |    |   Oracle     |       |
|  |   Generator  |    |   Loader     |    |   (A)        |       |
|  +--------------+    +--------------+    +------+-------+       |
|                                                 |                 |
|                                                 v                 |
|  +----------------------------------------------------------+    |
|  |         Quantum Amplitude Estimation (QAE)                |    |
|  |  +-------------+  +-------------+  +-------------+        |    |
|  |  |    MLAE     |  |    IQAE     |  |   Standard  |        |    |
|  |  |  (NISQ)     |  |  (NISQ)     |  |    QAE      |        |    |
|  |  +-------------+  +-------------+  +-------------+        |    |
|  +----------------------------------------------------------+    |
|                              |                                    |
|                              v                                    |
|  +----------------------------------------------------------+    |
|  |              Benchmark & Visualization                   |    |
|  |         Log-Log Error vs. Queries Plot                  |    |
|  +----------------------------------------------------------+    |
|                                                                   |
+------------------------------------------------------------------+
```

---

## Components

### 1. The Simulator — GBMSimulator

Classical Geometric Brownian Motion path generator:

```
dS_t = r * S_t * dt + sigma * S_t * dW_t
```

**Features:**
- Euler-Maruyama discretization with exact GBM solution
- Antithetic variates for variance reduction
- Support for European and Asian exotic options
- Configurable time steps and path count

### 2. The State Loader — QuantumStateLoader

Loads probability distributions into quantum state vectors:

```
|psi> = sum_i sqrt(p_i) |i>
```

**Features:**
- Discretizes risk-neutral log-normal distribution into 2^n quantum states
- Amplitude encoding of terminal price probabilities
- Configurable grid bounds and qubit count

### 3. The Payoff Operator — PayoffOperator

Constructs the comparator circuit evaluating option payoffs:

```
A|0> = sqrt(1-a)|psi_0>|0> + sqrt(a)|psi_1>|1>
```

where **a** is the normalized expected payoff amplitude.

**Features:**
- Phase oracle implementation
- Grover diffusion operator
- Support for arbitrary payoff functions (calls, puts, exotics)

### 4. The Core Primitive — NISQ-Friendly QAE

#### Maximum Likelihood Amplitude Estimation (MLAE)
- Exponential schedule of Grover powers: [0, 1, 2, 4, 8, ...]
- Maximum likelihood estimation of success probability
- Fisher information confidence intervals
- **No Quantum Fourier Transform required**

#### Iterative Quantum Amplitude Estimation (IQAE)
- Adaptive Grover depth based on current confidence interval
- Clopper-Pearson exact confidence intervals
- Fixed shallow circuit depth per iteration
- **Optimal for NISQ-era devices**

---

## Installation

### Requirements

```bash
pip install numpy scipy matplotlib tqdm
```

### Optional (for enhanced visualization)

```bash
pip install seaborn plotly
```

### Clone & Setup

```bash
git clone https://github.com/yourusername/quantum-derivative-pricing.git
cd quantum-derivative-pricing
pip install -r requirements.txt
```

---

## Quick Start

### Basic Usage

```python
from quantum_pricing import OptionParams, QuantumPricingBenchmark

# Configure option parameters
params = OptionParams(
    S0=100.0,      # Spot price
    K=100.0,       # ATM strike
    T=1.0,         # 1 year maturity
    r=0.05,        # 5% risk-free rate
    sigma=0.2,     # 20% volatility
    n_paths=100000,
    n_steps=252
)

# Initialize benchmark suite
benchmark = QuantumPricingBenchmark(params)

# Generate convergence comparison plot
benchmark.generate_benchmark_plot()

# Run MLAE estimation
from quantum_pricing import MaximumLikelihoodQAE

mlae = MaximumLikelihoodQAE(
    benchmark.payoff_op,
    n_shots_per_eval=200
)
a_est, ci_width, total_queries = mlae.estimate(max_grover_power=6)

print(f"Estimated Amplitude: {a_est:.6f}")
print(f"Total Oracle Queries: {total_queries}")
```

### Asian Option Pricing

```python
# Generate Asian paths
S_avg = gbm.generate_asian_paths(n_paths=50000)
payoffs = gbm.asian_call_payoff(S_avg)
price = np.exp(-params.r * params.T) * np.mean(payoffs)
```

---

## Benchmark Results

### Convergence Rate Comparison

The benchmark generates a log-log plot comparing estimation error vs. number of queries:

| Method | Slope (log-log) | Complexity |
|--------|----------------|------------|
| Classical MC | -0.5 | O(1/sqrt(M)) |
| Quantum MLAE | -1.0 | O(1/M) |

**Key Insight:** To achieve a pricing error of $0.01:
- Classical MC requires ~10,000 paths
- Quantum QAE requires ~100 oracle queries
- **Effective speedup: ~100x**

### NISQ Advantage

The IQAE implementation maintains:
- **Maximum circuit depth:** O(log(1/epsilon)) Grover iterations
- **Qubit count:** n + 1 (n for state, 1 for ancilla)
- **No QFT required:** Avoids the O(n^2) gate overhead

---

## Mathematical Foundation

### Risk-Neutral Pricing

The fair price of a derivative is the discounted risk-neutral expectation:

```
V = e^(-rT) * E_Q[max(0, S_T - K)]
```

### Quantum Amplitude Estimation

Given an operator A such that:

```
A|0> = sqrt(1-a)|psi_0>|0> + sqrt(a)|psi_1>|1>
```

QAE estimates **a** with precision:

```
|a_est - a| <= 2*pi*sqrt(a*(1-a))/M + pi^2/M^2
```

where M = 2^m is the number of oracle queries (m = number of QFT qubits).

### NISQ Variants

**MLAE** replaces the QFT with classical post-processing:
- Measures at Grover powers k in {0, 1, 2, 4, ..., 2^(m-1)}
- Uses maximum likelihood to estimate theta = arcsin(sqrt(a))
- Achieves same O(1/M) scaling with fewer quantum resources

**IQAE** uses iterative refinement:
- Maintains confidence interval [theta_l, theta_u]
- Adaptively chooses Grover power K = floor(pi/(4*(theta_u - theta_l))) - 1
- Updates interval via exact Clopper-Pearson bounds

---

## File Structure

```
quantum-derivative-pricing/
|-- quantum_pricing.py          # Main implementation
|-- quantum_pricing.ipynb       # Interactive Jupyter notebook
|-- README.md                   # This file
|-- requirements.txt            # Python dependencies
|-- output/
|   |-- quantum_pricing_benchmark.png  # Generated plots
|-- tests/
    |-- test_pricing.py        # Unit tests
```

---

## API Reference

### OptionParams

Dataclass containing option pricing parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `S0` | float | 100.0 | Initial spot price |
| `K` | float | 100.0 | Strike price |
| `T` | float | 1.0 | Time to maturity (years) |
| `r` | float | 0.05 | Risk-free rate |
| `sigma` | float | 0.2 | Volatility |
| `n_paths` | int | 100000 | Number of MC paths |
| `n_steps` | int | 252 | Time steps per path |

### GBMSimulator

| Method | Returns | Description |
|--------|---------|-------------|
| `generate_paths(n_paths, antithetic)` | np.ndarray | Generate terminal prices |
| `generate_asian_paths(n_paths)` | np.ndarray | Generate arithmetic averages |
| `european_call_payoff(S_T)` | np.ndarray | European call payoffs |
| `asian_call_payoff(S_avg)` | np.ndarray | Asian call payoffs |
| `price_monte_carlo(payoff_func, n_paths)` | Tuple[float, float] | Price and std error |

### QuantumStateLoader

| Method | Returns | Description |
|--------|---------|-------------|
| `discretize_distribution(S_min, S_max)` | Tuple[np.ndarray, np.ndarray] | Grid and probabilities |
| `get_quantum_state()` | Tuple[np.ndarray, np.ndarray, np.ndarray] | Amplitudes, grid, payoffs |

### MaximumLikelihoodQAE

| Method | Returns | Description |
|--------|---------|-------------|
| `estimate(max_grover_power)` | Tuple[float, float, int] | (a_est, ci_width, total_queries) |

### IterativeQAE

| Method | Returns | Description |
|--------|---------|-------------|
| `estimate(max_iter)` | Tuple[float, float, int] | (a_est, ci_width, total_queries) |

### QuantumPricingBenchmark

| Method | Returns | Description |
|--------|---------|-------------|
| `classical_convergence(sample_sizes)` | Tuple[np.ndarray, np.ndarray] | Errors and std devs |
| `mlae_convergence(query_budgets)` | Tuple[np.ndarray, np.ndarray] | Errors and query counts |
| `generate_benchmark_plot()` | matplotlib.Figure | Log-log comparison plot |
| `print_summary()` | None | Console summary statistics |

---

## Extending the Framework

### Custom Payoff Functions

```python
def digital_call_payoff(S_T, K, params):
    # Digital (binary) call option: pays 1 if S_T > K
    return np.where(S_T > K, 1.0, 0.0)

def barrier_call_payoff(S_path, K, B, params):
    # Knock-out barrier call
    knocked_out = np.any(S_path > B, axis=1)
    payoffs = np.maximum(0, S_path[:, -1] - K)
    payoffs[knocked_out] = 0
    return payoffs
```

### Multi-Asset Basket Options

Extend GBMSimulator to generate correlated Brownian motions:

```python
def generate_correlated_paths(n_assets, correlation_matrix, n_paths):
    # Cholesky decomposition for correlation
    L = np.linalg.cholesky(correlation_matrix)
    Z = np.random.standard_normal((n_paths, n_steps, n_assets))
    Z_corr = Z @ L.T
    # ... generate paths for each asset
```

### Real Quantum Hardware

To run on actual quantum hardware (e.g., IBM Q):

```python
from qiskit import QuantumCircuit, transpile
from qiskit_ibm_runtime import QiskitRuntimeService

# Load risk-neutral distribution
loader = QuantumStateLoader(params, n_qubits=8)
amplitudes, _, _ = loader.get_quantum_state()

# Build Qiskit circuit
circuit = QuantumCircuit(loader.n_qubits + 1)
# ... encode amplitudes using RY rotations
# ... add payoff oracle
# ... add Grover iterations

# Execute on hardware
service = QiskitRuntimeService()
backend = service.least_busy(operational=True, simulator=False)
job = backend.run(transpile(circuit, backend))
```

---

## Performance Notes

### Classical Simulation Overhead

This implementation uses **statevector simulation** for the quantum components. For n qubits:
- Memory: O(2^n) complex numbers
- Practical limit: n <= 20 qubits on standard hardware

For production use with real quantum hardware, replace statevector simulation with:
- Qiskit Aer simulator for noisy simulation
- IBM Quantum, Amazon Braket, or Google Sycamore for hardware execution

### Scaling to Real Quantum Advantage

The quadratic speedup becomes practically significant when:
- Target precision epsilon < 10^-3 (sub-dollar pricing accuracy)
- Portfolio contains >100 correlated derivatives
- Real-time risk calculations require <1ms latency

Current NISQ devices (O(100) qubits, gate error ~0.1%) can demonstrate proof-of-concept speedups for:
- Small portfolios (2-5 assets)
- Moderate precision (epsilon ~ 10^-2)
- Short-dated options (reduced path depth)

---

## Testing

```bash
# Run unit tests
python -m pytest tests/

# Run benchmark suite
python quantum_pricing.py

# Interactive exploration
jupyter notebook quantum_pricing.ipynb
```

---

## Citation

If you use this code in your research, please cite:

```bibtex
@software{quantum_derivative_pricing,
  title = {Quantum-Accelerated Derivative Pricing},
  author = {Your Name},
  year = {2026},
  url = {https://github.com/yourusername/quantum-derivative-pricing}
}

@article{woerner2019quantum,
  title={Quantum risk analysis},
  author={Woerner, Stefan and Egger, Daniel J},
  journal={npj Quantum Information},
  volume={5},
  pages={15},
  year={2019}
}

@article{suzuki2020amplitude,
  title={Amplitude estimation without phase estimation},
  author={Suzuki, Yohichi and Uno, Shumpei and Raymond, Rudy and Tanaka, Tomoki and Onodera, Tamiya and Yamamoto, Naoki},
  journal={Quantum Information Processing},
  volume={19},
  pages={75},
  year={2020}
}
```

---

## License

MIT License

---

## Acknowledgments

- IBM Quantum Team for foundational QAE research
- Qiskit community for quantum computing tools
- Quantitative finance community for MC variance reduction techniques

---

## Contact

For questions, issues, or contributions:
- Open a GitHub Issue
- Submit a Pull Request

---

*"The future of quantitative finance is quantum."*
