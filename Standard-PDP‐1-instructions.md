This applies to all models of the PDP-1.  They are:

| Op-Code     | Operation                                     | Octal Code |
| ----------- | -----------                                   | ---------- |
|`add Y`      | Add _C(Y)_ to _C(AC)_                         | 40         |
|`and Y`      | Logical AND of _C(Y)_ with _C(AC)_            | 02         |
| `cal`       | Equals `jda 100`                              | 16         |
| `dac Y`     | Deposit _C(AC)_ in _Y_                        | 24         |
| `dap Y`     | Deposit the address part of _A(C)_ in _Y_     | 26         |
| `dio Y`     | Deposit _C(I/O)_ into _Y_                     | 32         |
| `dip Y`     | Deposit instruction part of _A(C)_ in _Y_     | 30         |
| `div Y`     | Divide                                        | 56         |
| `dzm Y`     | Zero _C(Y)_                                   | 34         |
| `idx Y`     | Index _C(Y)_ and leave in _Y_ and _AC_        | 44         |
| `ior Y`     | Inclusive OR of _C(Y)_ with _C(AC)_           | 04         |
| `isp Y`     | Index and skip if result is positive          | 46         |
| `jda Y`     | Equals dac _Y_ plus jsp _Y_+1                 | 16         |
| `jfd Y`     | Jump memory field† according to _C(Y)_        | 12         |
| `jmp Y`     | Take next instruction from _Y_                | 60         |

† Memory address?

Taken from [PDP-1 Instruction List (1963)](https://bitsavers.org/pdf/dec/pdp1/F16A_PDP-1_Instruction_List_196307.pdf)