Currently, SMACK comes with the following tools in the bin directory:
* `llvm2bpl` is a bare-bone translator from LLVM bitcode into plain Boogie.
* `smackgen` generates output Boogie files specifically formatted for a chosen
  back-end verifier.
* `smackverify` is a tool for statically verifying properties of programs written in
  C/C++. For a given input program, the tool checks for violations of
  user-provided assertions.

Type `llvm2bpl.py -h`, `smackgen.py -h`, or `smackverify.py -h` for a full
list of supported command line options.


### Using The SMACK Verifier

Next, we illustrate how to verify the following simple C program using the SMACK
verifier:
```C
// simple.c
#include "smack.h"

int incr(int x) {
  return x + 1;
}

int main(void) {
  int a;

  a = 1;
  a = incr(a);
  assert(a == 2);
  return 0;
}
```
Note that this example can also be found in the smack/examples/simple
directory.

Simply run the SMACK verifier on your input C file:
```Shell
smackverify.py simple.c -o simple.bpl
```
SMACK should report no errors for this example.

Under the hood, SMACK first compiles the example into an LLVM bitcode file using Clang:
```Shell
clang -c -Wall -emit-llvm -O0 -g -I../../include/smack simple.c -o simple.bc
```
We use the `-g` flag to compile with debug information enabled, which the SMACK
verifier leverages to generate more informative error traces. Then, the generated bitcode
file is translated into Boogie code, which is in turn passed to the chosen back-end
verifier.