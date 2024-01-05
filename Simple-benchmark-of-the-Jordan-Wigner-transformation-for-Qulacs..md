In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_openfermion_op`. This function takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I implemented the Jordan-Wigner transformation. 

In this Wiki, I roughly compare the performance of the following two approaches to create `Observable` from an `InteractionOperator`:
- (conventional approach) Creating `Observable` by
  - first making `openfermion.QubitOperator` (we use `openfermion.jordan_wigner` for that) and then
  - making `Observable` (we use the existing function `create_observable_from_openfermion_text` for that).
- Directly creating `Observable` by using `create_observable_from_openfermion_op`, which is the new function I implemented.

# Environment
- Ubuntu 22.04LTS on WSL2
- Python 3.10.10 / OpenFermion 1.6.0 / openfermionpyscf 0.5
  - (I developed the new function on Qulacs at the commit [8d7ea8f55ebb88c759894d140c772f38000feb80](https://github.com/qulacs/qulacs/commit/8d7ea8f55ebb88c759894d140c772f38000feb80))
- CPU: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz (has 16 logical threads)
- Memory: 32GB DDR4. However, I could only use 16GB since I used WSL2. On WSL2 we can only use 50% of the machine's memory.

# Benchmark script

Below are the scripts that I used for the rough benchmark of the two approaches. I ran `run.sh` to get the benchmark results.

For the benchmarks I used H2, LiH, H2O and CH4.
- `run.sh`
```sh
#!/bin/bash

python bench.py h2
python bench.py lih
python bench.py h2o
python bench.py ch4
```
- `bench.py`
```python3
from argparse import ArgumentParser
from time import time

from openfermion import geometry_from_file, jordan_wigner
from openfermionpyscf import generate_molecular_hamiltonian

from qulacs.observable import (
    create_observable_from_openfermion_op,
    create_observable_from_openfermion_text,
)

parser = ArgumentParser()
parser.add_argument("molecular_name", type=str)
args = parser.parse_args()

basis = "ccpvdz"  # basis set
multiplicity = 1  # spin multiplicity

molecular_name: str = args.molecular_name
geometry = geometry_from_file(molecular_name + ".xyz")

# `hamiltonian` is an instance of `InteractionOperator`
hamiltonian = generate_molecular_hamiltonian(geometry, basis, multiplicity)

# Measure time for the conventional approach
start = time()
obs_before = create_observable_from_openfermion_text(str(jordan_wigner(hamiltonian)))
finish = time()
time_before = finish - start

# Measure time for the fucntion
start = time()
obs_after = create_observable_from_openfermion_op(hamiltonian)
finish = time()
time_after = finish - start


print(
    "| {} | {:d} | {:.4f} | {:.4f} |".format(
        molecular_name.upper(), hamiltonian.n_qubits, time_before, time_after
    )
)
```

# Results
In all benchmarks I set
- `multiplicity = 1`

The results are shown below
| Molecule | basis |number of qubits | time before (sec) [*1] | time after (sec) [*2] | speedup = (time after)/(time before)
| ----|----|---- | ----|---- | ---- |
| H2 | ccpvdz |20 | 0.5170 | 0.0020 | x 258.5 |
| LiH | ccpvdz | 38 | 10.2667 | 0.0674 | x 152.3 |
| H2O | ccpvdz |48 | 22.8711 | 0.1510 | x 151.5 |
| H2 | ccpvtz | 56 | 39.8235 | 0.2495 | x 159.6 |
| Glycine | sto-3g | 60 | 145.7167 | 1.9871 | x 73.3 |
| CH4 | ccpvdz |68 | 140.4355 | 1.5795 | x 88.9 |

for `GeneralQuantumOperator`
| Molecule | basis |number of qubits | time before (sec) [*1] | time after (sec) [*2] | speedup = (time after)/(time before)
| ----|----|---- | ----|---- | ---- |
| H2 | ccpvdz | 20 | 0.5052 | 0.0019 | 259.7 |
| LIH | ccpvdz | 38 | 9.9524 | 0.0783 | 127.1 |
| H2O | ccpvdz | 48 | 22.6313 | 0.1630 | 138.8 |
| CH4 | ccpvdz | 68 | 131.6751 | 1.4648 | 89.9 |
- [*1] "**time before (sec)**" is the time taken for
```python3
observable = create_observable_from_openfermion_text(str(jordan_wigner(hamiltonian)))
```
- [*2] "**time after (sec)**" is the time taken for
```python3
observable = create_observable_from_openfermion_op(hamiltonian)
```
