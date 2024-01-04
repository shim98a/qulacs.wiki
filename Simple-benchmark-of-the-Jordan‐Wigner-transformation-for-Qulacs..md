In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_of_interaction_op`. This function takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I implemented the Jordan-Wigner transformation. 

In this Wiki, I roughly compare the performance of the following two approaches to create `Observable` from an `InteractionOperator`:
- (conventional approach) Creating `Observable` by
  - first making `openfermion.QubitOperator` (we use `openfermion.jordan_wigner` for that) and then
  - making `Observable` (we use the existing function `create_observable_from_openfermion_text` for that).
- Directly creating `Observable` by using `create_observable_from_of_interaction_op`, which is the new function I implemented.

Below are the scripts I used for the rough benchmark of the two approaches.

### Conventional Approach
```python3

```