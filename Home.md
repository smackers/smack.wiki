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