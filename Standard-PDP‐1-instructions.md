This applies to all models of the PDP-1.  They are:

| Op-Code     | Operation                             | Octal Code |
| ----------- | -----------                           | ---------- |
|`add Y`      | Add _C(Y)_ to _C(AC)_                 | 40         |
|`and Y`      | Logical AND of _C(Y)_ with _C(AC)_    | 02         |
| `cal`       | Equals `jda 100`                      | 16         |
| `dac Y`     | Deposit _C(AC)_ in _Y_                | 24         |


Taken from [PDP-1 Instruction List (1963)](https://bitsavers.org/pdf/dec/pdp1/F16A_PDP-1_Instruction_List_196307.pdf)