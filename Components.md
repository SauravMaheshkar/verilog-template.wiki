# Components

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