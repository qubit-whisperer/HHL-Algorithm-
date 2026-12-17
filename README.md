# The HHL algorithm for linear systems

**Dr. Rachana Soni · Quantum algorithms teaching series**

How can a quantum computer recover a negative entry in a solution vector when every measurement probability is positive? Follow the Harrow–Hassidim–Lloyd algorithm from the eigenbasis of a matrix to a four-qubit Qiskit circuit.

| Study material | What you’ll learn | Editable source |
| --- | --- | --- |
| [Mathematical framework · 14 pages](HHL_Mathematical_Framework.pdf) | Derive the quantum Fourier transform, phase estimation, reciprocal rotation and uncomputation. Explore precision and computational cost. | [LaTeX](HHL_Mathematical_Framework.tex) |
| [Worked example · 5 pages](HHL_Worked_Example.pdf) | Calculate every intermediate state and predict the measurement counts. | [LaTeX](HHL_Worked_Example.tex) |
| [Qiskit experiment](HHL_Qiskit_Implementation.ipynb) | Build the circuit, verify amplitudes and reconstruct the solution from sampled measurements. | [Open in Colab](https://colab.research.google.com/github/qubit-whisperer/HHL-Algorithm-/blob/main/HHL_Qiskit_Implementation.ipynb) |

**Circuit guide** · Follow the eight numbered steps and the full four-qubit circuit on pages 13–14 of the framework or pages 4–5 of the worked example. The three circuit panels run in sequence from phase estimation through flag measurement.

## The problem

$$
\begin{pmatrix}3&1\\1&3\end{pmatrix}
\begin{pmatrix}x_1\\x_2\end{pmatrix}
=\begin{pmatrix}1\\0\end{pmatrix},
\qquad x=\frac18\begin{pmatrix}3\\-1\end{pmatrix}.
$$

The two clock qubits encode the eigenphases exactly. After selecting runs with the flag qubit equal to one, the system qubit holds the normalized solution. Measuring in the Z basis gives 90% and 10%. Measuring fresh copies in the X basis reveals the relative sign. The flag success rate gives the scale, and the original equations fix the overall sign.

| Quantity | Ideal | Saved Aer run |
| --- | ---: | ---: |
| Flag success rate in the Z experiment | 62.50% | 62.38% |
| First entry | 0.375 | 0.3733 |
| Second entry | −0.125 | −0.1288 |

The notebook uses 8,192 shots per basis for reconstruction. Its separate statevector check gives fidelity 1. This circuit uses rotations tailored to the two eigenvalues. The example demonstrates HHL mechanics and makes no claim of a speedup.

## Run locally

Use Python 3.12. Qiskit Aer runs locally without a hardware account.

```bash
git clone https://github.com/qubit-whisperer/HHL-Algorithm-.git
cd HHL-Algorithm-
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab HHL_Qiskit_Implementation.ipynb
```

On Windows PowerShell, replace the activation command with `.venv\Scripts\Activate.ps1`. In JupyterLab select **Run → Run All Cells**. In Colab, uncomment the installation line in the first code cell before running the notebook.

To edit the notes, open either LaTeX file in Overleaf or compile it twice with pdfLaTeX in a full TeX Live installation.

## Original paper

Harrow, Hassidim and Lloyd (2009), [Quantum Algorithm for Linear Systems of Equations](https://doi.org/10.1103/PhysRevLett.103.150502), Physical Review Letters 103, 150502.
