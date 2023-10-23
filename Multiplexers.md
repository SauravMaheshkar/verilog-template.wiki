Let's consider a simple 2-to-1 multiplexer and then generalize to a N-to-1 multiplexer.

```mermaid
graph TD;
    A[Input 0] -- Switch -->C;
    B[Input 1]-->C;
```

It can be written as:

```math
F =
\left\{
	\begin{array}{ll}
		I_0 & \mbox{if } S = 0 \\
		I_1 & \mbox{if } S = 1
	\end{array}
\right.
```


The corresponding Truth Table is 

| **S** | **$I_0$** | **$I_1$** | **F** |
|:--:|:--:|:--:|:--:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

Which has a boolean expression of the form `F = ~S & I[0] | S & I[1]`.

It's corresponding circuit looks like 

```mermaid
graph TD;
    A[Select] -- NOT -->C[AND];
    A[Select]-->E[AND];
    B[Input 0]-->C[AND];
    D[Input 1]-->E[AND];
    C[AND]-->F[OR];
    E[AND]-->F[OR];
    F[OR]-->G[F];
```

We recognise two units here:

### 1. The 1-to-2 line decoder

```mermaid
graph TD;
    A-- nand -->B[D0];
    A-->C[D1];
```

### 2. The 2-bit enable

```mermaid
graph TD;
    A-->C[AND];
    B-->C[AND];
    D-->F[AND];
    E-->F[AND];
    C-->G[Output 1];
    F-->H[Output 2];
```

## General Template

A General N-to-1 Multiplexer looks like this:

```mermaid
graph TD;
    A-- k -->B[k-to-N decoder];
    B-- N -->C[N-bit enable];
    D[Input]-- N -->C[N-bit enable];
    C[N-bit enable]-- N -->E[OR];
    E[OR]-->F[F];
```

References:

* [Multiplexers](https://youtu.be/Bd-G14YJCWE?si=X_i-7awmWcGA7gaw)