[![SOAR Lab](https://raw.github.com/wiki/smackers/smack/soarlab.png)](http://soarlab.org/) [![IMDEA Software Institute](http://www.software.imdea.org/img/logo.png)](http://software.imdea.org/)


At its core, SMACK is a translator from the [LLVM](http://www.llvm.org)
compiler's popular intermediate representation (IR) into the
[Boogie](http://boogie.codeplex.com) intermediate verification language (IVL).
Sourcing LLVM IR exploits an increasing number of compiler frontends,
optimizations, and analyses. Targeting Boogie exploits a canonical platform
which simplifies the implementation of algorithms for verification, model
checking, and abstract interpretation. The main purpose of SMACK is to decouple
the implementations of verification algorithms from the details of source
languages, and enable rapid prototyping on production code.  Our initial
experience verifying C language programs is encouraging: SMACK is competitive
in SV-COMP benchmarks, is able to translate large programs (100 KLOC), and is
used in several verification research prototypes.


## Table of Contents

* [[Home|Home]] (this page)
* [[Smackers|Smackers]]
* [[FAQ|FAQ]]
* [[Publications|Publications]]


## Requirements

SMACK depends on the following projects:
* [LLVM](http://www.llvm.org) (release [3.5.0](http://llvm.org/releases/download.html#3.5.0)),
  [Clang](http://clang.llvm.org) (release [3.5.0](http://llvm.org/releases/download.html#3.5.0))
* [Python](http://www.python.org) (version 2.7) for SMACK scripts
* [mono](http://www.mono-project.com) (version 3.8.0) for Boogie and Corral back-end verifiers

Currently, SMACK supports the following back-end verifiers:

* [Boogie](http://boogie.codeplex.com), default theorem prover is [Z3](http://z3.codeplex.com/)
* [Corral](http://corral.codeplex.com), default theorem prover is [Z3](http://z3.codeplex.com/)
* [Duality](http://corral.codeplex.com), default theorem prover is [Z3](http://z3.codeplex.com/)

see [here](https://github.com/smackers/smack/blob/master/bin/versions) for compatible version numbers of the aforementioned projects.

To configure, build, and install LLVM and Clang, follow their [Getting Started
Quickly](http://llvm.org/docs/GettingStarted.html#getting-started-quickly-a-summary)
summary. You have to build and install LLVM and Clang from sources since SMACK
does not build properly with their packaged versions. SMACK supports only major
LLVM releases and not the latest version found on its Subversion repository.
Therefore, instead of checking out LLVM from SVN, download its sources for the
required release as noted above.

## Supported Platforms

SMACK is known to work on the following platforms:
* Linux (Ubuntu)
* MacOS
* Cygwin


## Installation

### Fully Automated Installation, in Linux

To get you started with SMACK quickly on Linux, we provide a reference
installation script that downloads and installs mono, Z3, Boogie, Corral, LLVM/Clang,
and SMACK. Simply download
[build-linux.sh](http://github.com/smackers/smack/blob/master/bin/build-linux.sh)
and execute it.

Note that this script is primarily provided as a reference and we do not expect
it will work out-of-the-box on all platforms and required software
combinations. You can still give it a try and modify it based on your specific
needs.

### Fully Automated Installation, in Windows/Cygwin

Similarly to Linux, we provide a reference installation script that downloads
and installs LLVM/Clang and SMACK on Cygwin. Simply download
[build-cygwin.sh](http://github.com/smackers/smack/blob/master/bin/build-cygwin.sh)
and execute it.

Note that you will have to install Z3 and Boogie/Corral on your own, which
should be straightforward since these projects provide Windows installers.

**Known problems:**
We had problems building LLVM on some versions of Cygwin, although it works
perfectly fine on others. We still haven't figured out the exact combination on
which it always works.


### General Installation Guide

1. Checkout SMACK:
   ```Shell
   cd where-you-want-smack-source-to-live  
   git clone git@github.com:smackers/smack.git
   ```

2. Configure SMACK:
   ```Shell
   cd where-you-want-to-build-smack
   mkdir build (for building without polluting the source dir)
   cd build
   ../smack/configure --with-llvmsrc=<directory> --with-llvmobj=<directory> --prefix=<directory>
   ```
   Options for configure are:
   * `--with-llvmsrc=<directory>`  : Tell SMACK where the LLVM source tree is located [required].
   * `--with-llvmobj=<directory>`  : Tell SMACK where the LLVM object tree is located [required].
   * `--prefix=<directory>`        : Specify full pathname of where you want SMACK installed [required].
   * `--enable-optimized`          : Compile with optimizations enabled [default is NO].
   * `--enable-assertions`         : Compile with assertion checks enabled [default is YES].

3. Build and install SMACK:
   ```Shell
   make
   make install
   ```
   If everything goes well, you should now have `bin/smack` binary
   (or `smack.exe` on Cygwin) in the SMACK installation directory.

4. Create an environment variable called `BOOGIE` containing a Boogie invocation
   command for your platform. For example:
   ```Shell
   export BOOGIE="mono /home/john/Boogie/Binaries/Boogie.exe"
   ```
   Similarly, if using Corral create an environment variable called `CORRAL`.

**Important note:**
LLVM/Clang binaries (e.g., `clang`, `llvm-link`, `opt`) should all be in your `PATH`,
as well as your `smack-install-dir/bin` directory!


### Running Regression Tests

To make sure SMACK has been installed properly, run its regression tests. Go
to smack/test directory and execute the regression test script with `./regtest.py`.
Corral is used as the default verifier for running regressions, which can
be easily changed using command line option `--verifier`, for example
`./regtest.py --verifier boogie`. All tests should pass.


## SMACK Tools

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

### Writing Boogie Code Directly in C Programs

In order to pass custom Boogie code through SMACK's translation from C code,
SMACK interprets calls to the following procedures (declared in `smack.h`)
specially:

* `void __SMACK_code(const char *fmt, ...);`

* `void __SMACK_decl(const char *fmt, ...);`

* `void __SMACK_top_decl(const char *fmt, ...);`

SMACK translates the call `__SMACK_code("assume x == y;")` directly into the
Boogie statement `assume x == y;`. For variable declarations, SMACK translates
the call `__SMACK_decl("var x: int;")` into a declaration `var x: int;` in the
calling procedure, and the call `__SMACK_top_decl("var y: int;")` into a global
declaration `var y: int`. This last form can in fact be used for any kind of
global declaration, for instance,
````
__SMACK_top_decl("function f(int,int) returns (int);")
__SMACK_top_decl("axiom f(0,0) == 10;")
````
declares a Boogie function `f` constrained by the axiom `f(0,0) == 10`.

Given this functionality, it can also be useful to write custom Boogie code
which uses program values defined in the source-level C code. This is made
possible by interpreting the string passed as the first argument to
`__SMACK_code`, `__SMACK_decl`, and `__SMACK_top_decl` as a format string, in
which each occurrence of the `@` symbol is replaced by a subsequent argument.
For instance, consider the following implementations of `smack.h`
````
void assert(bool v) {
  __SMACK_code("assert @ != 0;", v);
}
void assume(bool v) {
  __SMACK_code("assume @ != 0;", v);
}
````
SMACK interprets the `@` symbol by inserting the value of the C variable `v`.

One application of this functionality which has been valuable to the authors of
SMACK is in encoding concurrency primitives into the generated Boogie code. The
following generates four procedure calls marked as _asynchronous_:
````
__SMACK_decl("var x: int;");
__SMACK_code("call {:async} @(@);", Push, 1);
__SMACK_code("call {:async} @(@);", Push, 2);
__SMACK_code("call {:async} x := @();", Pop);
__SMACK_code("call {:async} x := @();", Pop);
````
While the `{:async}` attributes have no intrinsic meaning in Boogie, they can be
used as directives for other tools that interpret concurrency primitives, such
as Corral.

## Support

* For general questions, first consult the [[FAQ|FAQ]].

* If something is otherwise broken or missing, open an [issue](https://github.com/smackers/smack/issues).

* As a last resort, send mail to 
  [Michael](mailto:michael.emmi@gmail.com), [Zvonimir](mailto:zvonimir@cs.utah.edu), or both.

* To stay informed about updates, you can either watch SMACK's Github page,
  or you can join [SMACK's Google Group](http://groups.google.com/group/smack-dev)
  mailing list.  Even without a Google account, you may join by sending mail to
  [smack-dev+subscribe@googlegroups.com](mailto:smack-dev+subscribe@googlegroups.com).

## Acknowledgements

SMACK project is partially supported by NSF award CCF 1346756 and Microsoft Research SEIF award. We also rely on University of Utah's [Emulab](http://www.emulab.net/) infrastructure for extensive benchmarking of SMACK.