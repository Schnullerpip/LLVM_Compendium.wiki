In LLVM the optimizer is organized as a pipeline of distinct optimization passes
most optimizations follow a simple three-part structure:

* Look for a pattern to be transformed.
* Verify that the transformation is safe/correct for the matched instance.
* Do the transformation, updating the code.

The most trivial optimization is pattern matching on arithmetic identities, such as:
for any integer X, `X-X is 0`,` X-0 is X`, `(X*2)-X is X`

see [doc](http://www.aosabook.org/en/llvm.html)

> Each **LLVM pass is written as a C++ class** that derives (indirectly) from the **Pass** class. Most passes are written in a single .cpp file, and their subclass of the Pass class is defined in an anonymous namespace (which makes it completely private to the defining file). In order for the pass to be useful, code outside the file has to be able to get it, so a single function (to create the pass) is exported from the file. These passes are compiled into one or more .o files, which are then built into a series of archive libraries (.a files on Unix systems)

Once compiled into LLVM bitcode, a program can be manipulated with the LLVM tools from the LLVM suite.