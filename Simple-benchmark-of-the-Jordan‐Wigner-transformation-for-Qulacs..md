In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_of_interaction_op`. This function takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I implemented the Jordan-Wigner transformation. 

In this Wiki, I roughly compare the performance of the following two approaches to create `Observable` from an `InteractionOperator`:
- (conventional approach) Creating `Observable` by
  - first making `openfermion.QubitOperator` (we use `openfermion.jordan_wigner` for that) and then
  - making `Observable` (we use the existing function `create_observable_from_openfermion_text` for that).
- Directly creating `Observable` by using `create_observable_from_of_interaction_op`, which is the new function I implemented.

# Benchmark scripts (examples)

Below are the example scripts (for H2) I used for the rough benchmark of the two approaches.

- Conventional Approach
```python3
from time import time
from openfermion import jordan_wigner
from openfermionpyscf import generate_molecular_hamiltonian
from qulacs.observable import create_observable_from_openfermion_text

basis = "sto-3g"  # basis set
multiplicity = 1  # spin multiplicity
geometry = [("H",(0,0,0)),("H", (0,0,0.45))]  # coordinates for atoms

# `hamiltonian` is an instance of `InteractionOperator`
hamiltonian = generate_molecular_hamiltonian(geometry, basis, multiplicity)

start = time()
observable = create_observable_from_openfermion_text(str(jordan_wigner(hamiltonian)))
finish = time()

print(finish - start)
```

- Appoach using the new function
```python3
from time import time
from openfermionpyscf import generate_molecular_hamiltonian
from qulacs.observable import create_observable_from_of_interaction_op

basis = "sto-3g"  # basis set
multiplicity = 1  # spin multiplicity
geometry = [("H",(0,0,0)),("H", (0,0,0.45))]  # coordinates for atoms

# `hamiltonian` is an instance of `InteractionOperator`
hamiltonian = generate_molecular_hamiltonian(geometry, basis, multiplicity)

start = time()
observable = create_observable_from_of_interaction_op(hamiltonian)
finish = time()

print(finish - start)
```

# Results

| Molecule | basis | n_qubits | time (before) | time (after)
| ----|---- | ----|---- | ----|
| H2 | TD3 | TD1 | TD3 | TD3 |
| H2O | TD4 | TD1 | TD3 | TD3 |
| H2O | TD4 | TD1 | TD3 | TD3 |

- "**time (before)**" is the time measured with the script for the conventional approach. It's the time taken for
```python3
observable = create_observable_from_openfermion_text(str(jordan_wigner(hamiltonian)))
```
- "**time (after)**" is the time measured with the script for the new approach. It's the time taken for
```python3
observable = create_observable_from_of_interaction_op(hamiltonian)
```
