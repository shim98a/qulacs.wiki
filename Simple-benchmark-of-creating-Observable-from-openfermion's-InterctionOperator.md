In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_of_interaction_op`, which takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I used the Jordan-Wigner transformation. 

In this document, I compare the performance of the following two programs where an `Observable` is created from `InteractionOperator`:
- a
- a