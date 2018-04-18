## clang-query
useful REPL interface for the ASTMatchers API to be used like this:
> ``$clang-query test.cpp --``
> ``$clang-query> match fieldDecl()``
> ``$clang-query> quit``
so kann man diverse Matcher testen 


## llvm-ar
The archiver produces an archive containing the given LLVM bitcode files, optionally with an index for faster lookup.

## llvm-as
The assembler transforms the human readable LLVM assembly to LLVM bitcode.

## llvm-dis
The disassembler transforms the LLVM bitcode to human readable LLVM assembly.

## llvm-link
llvm-link, not surprisingly, links multiple LLVM modules into a single program.

## lli
lli is the LLVM interpreter, which can directly execute LLVM bitcode (although very slowly...). For architectures that support it (currently x86, Sparc, and PowerPC), by default, lli will function as a Just-In-Time compiler (if the functionality was compiled in), and will execute the code much faster than the interpreter.

## llc
llc is the LLVM backend compiler, which translates LLVM bitcode to a native code assembly file.

## opt
opt reads LLVM bitcode, applies a series of LLVM to LLVM transformations (which are specified on the command line), and outputs the resultant bitcode. ‘opt -help‘ is a good way to get a list of the program transformations available in LLVM.

opt can also run a specific analysis on an input LLVM bitcode file and print the results. Primarily useful for debugging analyses, or familiarizing yourself with what an analysis does.