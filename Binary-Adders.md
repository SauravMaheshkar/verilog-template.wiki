Let's start with Half Adders and then generalize

The most basic truth table is of the form

| A | B | **C** | **S** |
|:--:|:--:|:--:|:--:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

We can break this down into two individual formulas as :
* `C = A&B`
* `S = ~A&B | A&~B` which can be simplified as $S = A \oplus B$ (`A XOR B`)

This leads to the half adder design which is as follows:

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.ytimg.com%2Fvi%2FATLHZvrB6xg%2Fmaxresdefault.jpg&f=1&nofb=1&ipt=89b5c37e4dfaf2b97d25f11432e450896e52bada682f8f7e6c2d9380369384a7&ipo=images)

We can now extend this definition to the full adder which allows for an extra "carry in" as a input.

| $C_{in}$| A | B | **$C_{out}$** | **S** |
|:--:|:--:|:--:|:--:|:--:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

The corresponding binary expressions (with some manipulation) are as follows:

* Carry out = `AB + Cin(A XOR B)`
* Sum = `Cin XOR A XOR B`

The full adder design is as follows which itself has two half adder units in it:

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.engineersgarage.com%2Fwp-content%2Fuploads%2F2020%2F09%2Ffull-adder-ckt.png&f=1&nofb=1&ipt=4adc1e832d91ce534b56a79b75ceb14af0cb9287cb05de667de1848eebc6c323&ipo=images)