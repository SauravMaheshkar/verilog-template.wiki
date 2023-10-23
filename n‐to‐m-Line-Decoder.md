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