
# Interfacing with Clang/LLVM:
There are 3 ways to interface with clang depending on your application, the following is an excerpt from this [overview](http://clang.llvm.org/docs/Tooling.html) describing the most suitable one for us:

> **Clang Plugins** allow you to run additional actions on the AST as part of a compilation. Plugins are dynamic libraries that are loaded at runtime by the compiler, and they’re easy to integrate into your build environment.
> 
> Canonical examples of when to use Clang Plugins:
> * special lint-style warnings or errors for your project
> * creating additional build artifacts from a single compile step
> 
> Use Clang Plugins when you…:
> * need your tool to rerun if any of the dependencies change
> * want your tool to make or break a build
> * need full control over the Clang AST
> 
> Do not use Clang Plugins when you…:
> * want to run tools outside of your build environment
> * want full control on how Clang is set up, including mapping of in-memory virtual files
> * need to run over a specific subset of files in your project which is not necessarily related to any changes which would trigger rebuilds

> If you need to analyze or modify code at the source level, Clang is better than LLVM. Doing analysis with LLVM means you must use LLVM’s internal representation of the code, which is similar to assembly.

