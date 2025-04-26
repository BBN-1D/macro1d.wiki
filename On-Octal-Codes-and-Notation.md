DEC had a way of writing octal codes in some documentation as just a two digit octal code.  These only appeared with the basic instructions like logical, storage, and arithmetic instructions.  All numbers, unless otherwise stated, are in octal.

When expanded, they usually are actually the octal code + a series of 4 zeroes.  For example: `add`, two digit octal code 40, is actually 400000.  There are exceptions, like `xor` (06, or 060000) or operations the indirect register, in some cases (`jmp i` is 61xxxx--where xxxx is an address).

Also, two instructions share the same octal code: `xx` and `hlt`.  These are the two halt instructions.  They also don't follow the standard formation. Their octal code is 760400.  It also supported microcoding the instructions as seen in Spacewar!.


