In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_openfermion_op`. This function takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I implemented the Jordan-Wigner transformation. 

In this Wiki, I roughly compare the performance of the following two approaches to create `Observable` from an `InteractionOperator`:
- (conventional approach) Creating `Observable` by
  - first making `openfermion.QubitOperator` (we use `openfermion.jordan_wigner` for that) and then
  - making `Observable` (we use the existing function `convert_openfermion_op` for that).
- Directly creating `Observable` by using `create_observable_from_openfermion_op`, which is the new function I implemented.

# Environment
- Ubuntu 22.04LTS on WSL2
- Python 3.10.10 / OpenFermion 1.6.0 / openfermionpyscf 0.5
  - (I developed the new function on Qulacs at the commit [8d7ea8f55ebb88c759894d140c772f38000feb80](https://github.com/qulacs/qulacs/commit/8d7ea8f55ebb88c759894d140c772f38000feb80))
- CPU: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz (has 16 logical threads)
- Memory: 32GB DDR4. However, I could only use 16GB since I used WSL2. On WSL2 we can only use 50% of the machine's memory.

# Benchmark script

Below are the scripts that I used for the rough benchmark of the two approaches. I ran `run.sh` to get the benchmark results.

For the benchmarks I used H2, LiH, H2O, CH4 and CO2.
- `run.sh`
```sh
#!/bin/bash

python bench.py h2
python bench.py lih
python bench.py h2o
python bench.py ch4
python bench.py co2
```
- `bench.py`
```python3
from argparse import ArgumentParser
from time import time

from openfermion import geometry_from_file, jordan_wigner
from openfermionpyscf import generate_molecular_hamiltonian

from qulacs.observable import (
    create_observable_from_openfermion_op,
)
from qulacs.utils import convert_openfermion_op

parser = ArgumentParser()
parser.add_argument("molecular_name", type=str)
args = parser.parse_args()

basis = "ccpvdz"  # basis set
multiplicity = 1  # spin multiplicity

molecular_name: str = args.molecular_name
geometry = geometry_from_file(molecular_name + ".xyz")

# `hamiltonian` is an instance of `InteractionOperator`
hamiltonian = generate_molecular_hamiltonian(geometry, basis, multiplicity)

n_qubits = hamiltonian.n_qubits

# Measure duration for taken for the conventional approach
start = time()
obs_before = convert_openfermion_op(jordan_wigner(hamiltonian), n_qubits)
finish = time()
time_before = finish - start

# Measure duration taken for the new function
start = time()
obs_after = create_observable_from_openfermion_op(hamiltonian)
finish = time()
time_after = finish - start


print(
    "| {} | {} | {:d} | {:.4f} | {:.4f} | {:.1f} |".format(
        molecular_name.upper(),
        basis,
        hamiltonian.n_qubits,
        time_before,
        time_after,
        time_before / time_after,
    )
)
```

# Results

The results are shown below
| Molecule | number of qubits | time before (sec) [*1] | time after (sec) [*2] |
| ----|---- | ----|---- | 
| H2 | 20 | 0.5088 | 0.0022 | 
| LiH | 38 | 9.6098 | 0.0991 | 
| H2O | 48 | 21.1508 | 0.2058 |
| CH4 | 68 | 129.9373 | 1.6031 |
| CO2 | 84 | 224.3241 | 2.2575 |

---
[*1] It is the duration taken for running

```python3
obs_before = convert_openfermion_op(jordan_wigner(hamiltonian), n_qubits)
```

[*2] It is the duration taken for running
```python3
observable = create_observable_from_openfermion_op(hamiltonian)
```
