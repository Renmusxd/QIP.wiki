# Pipelines
This page will serve as home to a list of pipeline operations as well as basics for constructing pipelines

# Pipeline construction
A pipeline starts with some pipeline objects. Currently the only objects which do not require input are Qubits:
```python
q = Qubit(n=1)
```
We can perform an operation on a pipeline object by constructing around it:
```python
h = H(q)
```
A pipeline isn't truly constructed until `run` is called on a pipeline object, but the graph between objects is saved, `h` knows that it depends on `q`. When we run the pipeline on `h` it will run everything required to satisfy all dependencies recursively.

```python
output_state, classical_bits = h.run(feed={q: 0})
```
Here the `feed` keyword argument tells the pipeline what values to substitute for pipeline objects. Their dependencies (if any) don't need to be run. Qubits may have default values assigned but without one default to 0 (a vector of size 2^n with a 1.0 in the first position).

# List of pipeline operations:
These can all be found in `qip.operators`

## Not
Not gate (flips coefficient of 0 and 1 states for given qubits)

## H
[Hadamard gate](https://en.wikipedia.org/wiki/Quantum_logic_gate#Hadamard_gate) on each given input qubit. Often used to place 0 state into superposition of 0 and 1.

## R
[Rotation/Phase gate](https://en.wikipedia.org/wiki/Quantum_logic_gate#Phase_shift_('%22%60UNIQ--postMath-0000002D-QINU%60%22')_gates) applies complex phase to 1 state relative to 0. Also implemented is the Rm variant where the phase is pi/2^m for a given value of m.

## Swap
[Swap gate](https://en.wikipedia.org/wiki/Quantum_logic_gate#Swap_(SWAP)_gate) swaps the states of two qubits. 

## C(Op)
Controlled Operation gates are used to control whether an operation is applied based on the value of the control bit. Takes at least two inputs (where first is used as control and remaining are passed to Op). Examples include [C(Not)](https://en.wikipedia.org/wiki/Controlled_NOT_gate), [C(Swap)](https://en.wikipedia.org/wiki/Quantum_logic_gate#Fredkin_(CSWAP)_gate), and [C(C(Not))](https://en.wikipedia.org/wiki/Quantum_logic_gate#Toffoli_(CCNOT)_gate) / [Toffoli](https://en.wikipedia.org/wiki/Quantum_logic_gate#Toffoli_(CCNOT)_gate).

Any matrix operation (all above) can be turned into the controlled variant by applying `C`:
```python
q1 = Qubit(n=1)
q2 = Qubit(n=1)
cn1, cn2 = C(Not)(q1, q2)
```
here `q1` acts as the control bit and `q2` will receive the `Not` operation.

For those developing their own operations, you can override the `wrap_op_hook(self, opclass)` function to construct your own implementation of `C(your_op)` if it's not a `MatrixOp` subclass. 

## F
The F operation is used to insert arbitrary functions into your pipeline. It takes two qubit registers which we will call `q1` and `q2` and a function `f(x)`
The F operation will map each qubit state `|q1=x,q2=0>` to `|x,f(x)>`. Assumes that `q2` is always in the 0 state, results not guaranteed otherwise.

# Measurement
In order to be more akin to a real quantum computer, and to better handle the potentially large quantum states, a few measurement pipeline objects have been added.
These can all be found in `qip.qip`

## Measure
Measure can be applied like any other pipeline object, but it cannot be used as input to any further quantum operations. It effectively _eats_ the qubits it takes as input. The results of the measurement (choice from among probability distribution) are stored in the output dictionary from running the pipeline:
```python
q1 = Qubit(n=1)
q2 = Qubit(n=1)
cn1, cn2 = C(Not)(q1, q2)
m = Measure(cn2)
state, classic = m.run()

measured, p_measure = classic[m]
```

Here we will get `measured == 0` with chance `p_measure=1.0`, though if instead we wrote

```python
q1 = H(Qubit(n=1))
...
```
We would instead get `measured == 0` or `1` each with chance `p_measure=0.5`.

## StochasticMeasure
This acts as a nop on the quantum state but populated the classic map with a probability distribution over the possible values of the input qubits. It acts as though it were a set of repeated experiments.
```python
q1 = Qubit(n=1)
q2 = Qubit(n=1)
cn1, cn2 = C(Not)(q1, q2)
sm = StochasticMeasure(cn1, cn2)
sm1, sm2 = sm.split()
m = Measure(sm2)
state, classic = m.run()

distribution = classic[sm]
```
Here we find `distribution == [0.5, 0, 0, 0.5]`, showing equal probability of `|0,0>` and `|1,1>`

Notice the `.split()` call to break the measure into output qubits with the same indices as the input qubits. This is done by default in most other operations (this is a small api difference which is still being debated and may change in the next major version).
