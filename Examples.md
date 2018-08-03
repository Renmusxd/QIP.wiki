# Basic Circuit and Operation
Constructing basic circuits is easy:
```python
from qip.operators import Qubit, H
q = Qubit(n=1)
h = H(q)
```
All circuits are run the same way:
```python
quantum_state, classic_map = h.run()
```
`quantum_state` is the vector of complex numbers for the wavefunction. classic_map is a map from measurement objects to their measured values, more on that later.

Qubits cannot be cloned, thus at this time you cannot reuse qubit variables
```python
q = Qubit()
h = H(q)
n = Not(q)  # Raises exception to prevent cloning!
```

Multi qubit circuits are natural extensions:
```python
q1 = Qubit(n=1)
q2 = Qubit(n=2)
h1, h2 = H(q1, q2)

o, c = h1.run()
# equivalently, since the same circuit is run for h2
o, c = h2.run()
```
# Qubit bundles
Each Qubit object can represent multiple qubits
```python
q = Qubit(n=10)
h = H(q)
```

The `Qubit` constructor and `.split(...)` function are used to manipulate these bundles.
```python
q1 = Qubit(n=5)
q2 = Qubit(n=5)
h1 = H(q1)
q3 = Qubit(h1, q2)
# q3 represents n=10 qubits
```

# Measurement
Measurements are easily performed like many other operation.
```python
q1 = Qubit(n=5)
q2 = Qubit(n=5)
q = Qubit(H(q1), q2)
m = Measure(q)

_, classic_map = m.run()
# now we can work with classic_map[m] = (measured_value, probability_of_measurement)
```
Since the measurement operator worked on all 10 qubits, therefore the quantum state has no qubits left over, and is size 0. If it measured only a subset then the quantum state would represent the leftovers.

