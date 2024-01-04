In the [jordan-wigner branch](https://github.com/shim98a/qulacs/tree/jordan-wigner), I added a new function named `create_observable_from_of_interaction_op`, which takes openfermion's `InteractionOperator` as its argument and returns qulacs's `Observable`. In that function, I implemented the Jordan-Wigner transformation. 

In this document, I roughly compare the performance of the following two programs where an `Observable` instance is created from an `InteractionOperator` instance:
- (conventional approach) Creating `Observable` by first making `openfermion.QubitOperator` using `openfermion.jordan_wigner` and then making `Observable` using `create_observable_from_openfermion_text`.
- 