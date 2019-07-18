### [Rvalue reference](https://stackoverflow.com/questions/28483250/rvalue-reference-is-treated-as-an-lvalue)
- temporary variable
- RVO / NRVO
- RAII ( ownership )
- referece collapsing
  - An rvalue reference to an rvalue reference becomes (“collapses into”) an rvalue reference.
  - All other references to references (i.e., all combinations involving an lvalue reference) collapse into an lvalue reference.