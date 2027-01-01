# Day 01 – Concept Summary

These notes index the topics covered in the handwritten study pages. See [Handwritten-Notes.pdf](Handwritten-Notes.pdf) for the original work and diagrams.

## Classical bit and qubit

- A classical bit represents either `0` or `1`.
- A qubit can be in a quantum state that is a superposition of the basis states `|0⟩` and `|1⟩`.

## Superposition

A qubit can be in a linear combination of the computational basis states:

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,
\qquad |\alpha|^2 + |\beta|^2 = 1.
\]

The amplitudes determine the probabilities of the measurement outcomes.

## Quantum gates and circuits

Quantum gates are operations that transform qubit states. Circuits arrange gates in sequence and may act on one or more qubits. The handwritten notes use the Hadamard gate (`H`) as an example.

## Measurement

Measurement produces a classical outcome. For a qubit in superposition, measuring in the computational basis gives either `0` or `1` with probabilities determined by the state amplitudes.

## Interference

Quantum amplitudes can reinforce or cancel one another. Quantum algorithms use gate sequences to increase the probability of desired outcomes and reduce the probability of undesired outcomes.

## Entanglement

Entangled qubits have a joint state that cannot be described as independent states for each qubit. Their measurement outcomes can be correlated.

## Further learning

The Day 1 workbook introduces IBM Qiskit as a tool for learning and experimenting with quantum circuits.
