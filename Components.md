## 2 bit comparator

Depending on the opcode compares two 2-bit values.

### Greater Than (>)

For the greater than operation, the truth table is as follows:

| **A0** | **A1** | **B0** | **B1** | **F** |
|:----:|:----:|:----:|:----:|:---:|
| 0  | 0  | 0  | 0  | 0 |
| 0  | 0  | 0  | 1  | 0 |
| 0  | 0  | 1  | 0  | 0 |
| 0  | 0  | 1  | 1  | 0 |
| 0  | 1  | 0  | 0  | 1 |
| 0  | 1  | 0  | 1  | 0 |
| 0  | 1  | 1  | 0  | 0 |
| 0  | 1  | 1  | 1  | 0 |
| 1  | 0  | 0  | 0  | 1 |
| 1  | 0  | 0  | 1  | 1 |
| 1  | 0  | 1  | 0  | 0 |
| 1  | 0  | 1  | 1  | 0 |
| 1  | 1  | 0  | 0  | 1 |
| 1  | 1  | 0  | 1  | 1 |
| 1  | 1  | 1  | 0  | 1 |
| 1  | 1  | 1  | 1  | 0 |

The optimised Boolean expression is: `F = (A[1] & ~B[1]) | (A[0] & ~B[0] & ~B[1]) | (A[0] & A[1] & ~B[0])`

Resources: 

* [Simple Combinational Logic Design in Verilog - Youtube Video by Derek Johnston](https://youtu.be/-EKjm7G4HcI?si=tkNV6XICZgcAqEAy)

```
@inproceedings{Anjuli20132BitMC,
  title={2-Bit Magnitude Comparator Design Using Different Logic Styles},
  author={Anjuli and Satyajit Anand},
  year={2013},
  url={https://api.semanticscholar.org/CorpusID:19375807}
}
```

## n-to-m Line Decoder

Here n represents the number of inputs and m represents the number of outputs.

We start of by defining a simple 1-to-2 line decoder, the truth table is as follows:

| **A** | **D0** | **D1** |
|:----:|:----:|:----:|
| 0 | 1 | 0 |
| 1 | 0 | 1 | 

Using this table we can infer that `D0(A) = ~A` and `D1(A) = (A)`

```mermaid
graph TD;
    A-- nand -->B[D0];
    A-->C[D1];
```

To generalize we use this basic step and expand using the following steps:

1) k = n (of the decoder we want to construct)
2) use $2^k$ AND gates as the output
3) If k is even we use 2 x ($\frac{k}{2}$) line decoders
4) if k is odd we use a $\frac{k+1}{2}$ and $\frac{k-1}{2}$ line decoder