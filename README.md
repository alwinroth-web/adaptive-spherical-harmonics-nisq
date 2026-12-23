# Adaptive Spherical-Harmonic Basis Sets for NISQ Quantum Chemistry (70.8% Qubit Reduction)

**Author:** Alwin Roth (Independent Researcher,) 
**ORCID:** [0009-0009-9467-0956](https://orcid.org)  
**Preprint (Zenodo / CERN):**  https://zenodo.org/records/24387206 
**License:** MIT License
## Implementation Playbook & Enterprise R&D

* **Step-by-Step Mathematical Playbook + Extended Benchmark Bundle ($199):** [Download on Gumroad](https://alwinroth.gumroad.com/l/quantum-bohr-basis-pack)
* **Custom SDK Integration (Qiskit, PennyLane, NVIDIA CUDA-Q, Azure Quantum, Amazon Braket, Riverlane Deltaflow, Qunasys QURI Parts, SpinQit, OriginQ QPanda & more) & Commercial Licensing (US, UK, Switzerland, Japan, South Korea, China & APAC):** [Book a 15-minute technical call with Alwin Roth](https://cal.com)


---

## Overview

Near-term Intermediate-Scale Quantum (NISQ) simulations of molecular electronic structure are heavily constrained by qubit counts and circuit depth when using standard Gaussian-type orbital (GTO) basis sets.

This repository provides the reference Python implementation of an **AI-trained adaptive spherical-harmonic basis set** anchored on the Bohr radius ($a_0$). By embedding exact rotational and orbital symmetries directly into the basis construction, this approach reduces the required qubit register by **70.8%** while preserving chemical accuracy and physical symmetries.

---

## Key Benchmark Results ($\text{H}_2\text{O}$)

| Representation / Basis Set | Required Qubits | Qubit Overhead Reduction | Symmetry Preservation |
| :--- | :---: | :---: | :---: |
| Standard Basis (Reference) | **48 qubits** | Baseline | Standard |
| **AI-Adaptive Spherical Harmonics (This Work)** | **14 qubits** | **-70.8%** | **Exact ($SO(3)$ / Orbital)** |

---

## Repository Structure

* `README.md` — Project overview, mathematical summary, and benchmark table.
* `h2o_adaptive_basis.py` — Python implementation generating the Bohr-anchored adaptive spherical-harmonic basis and evaluating the reduced Hamiltonian for $\text{H}_2\text{O}$.

---

## Quick Start

1. **Install dependencies:**
   ```bash
   pip install numpy scipy
   ```

2. **Run the $\text{H}_2\text{O}$ qubit-reduction benchmark:**
   ```bash
   python h2o_adaptive_basis.py
   ```

---

## Citation

If you use this code or benchmark in your research, please cite the open-access Zenodo preprint:

```bibtex
@misc{roth2026adaptive,
  author       = {Roth, Alwin},
  title        = {AI-Trained Adaptive Spherical-Harmonic Basis Sets for Near-Term Quantum Chemistry},
  year         = {2026},
  publisher    = {Zenodo},
  url          = {https://zenodo.org/records/24387206}
}
```

---

## Contact

For scientific discussions, NISQ benchmarking collaborations (CUDA-Q, Qiskit, Cirq, Mitiq), or feedback:  
* **ORCID:** [0009-0009-9467-0956](https://orcid.org)  
* **Email:** alwin.roth@gmx.fr
