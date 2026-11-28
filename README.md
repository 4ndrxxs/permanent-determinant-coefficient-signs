# Determinant and permanent coefficient signs

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#permanent-and-hessian-results).

Can local row and column signs or scalar weights account for the coefficient differences between the determinant and permanent after partitioning the variables?

## Theorem

For a two-part partition, row and column signs identify the coefficient matrices over any commutative ring. At every order from four, a three-part partition obstructs arbitrary local reweighting in characteristic different from two.

## Proof

The main Lean files are listed in reading order.

- [PermanentCoefficientSigns](verification/permanent/PermanentCoefficientSigns.lean)
- [PermanentThreeColour](verification/permanent/PermanentThreeColour.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources


The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
