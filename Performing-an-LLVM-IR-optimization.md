most optimizations follow a simple three-part structure:

* Look for a pattern to be transformed.
* Verify that the transformation is safe/correct for the matched instance.
* Do the transformation, updating the code.

The most trivial optimization is pattern matching on arithmetic identities, such as: for any integer X, X-X is 0, X-0 is X, (X*2)-X is X

see [doc](http://www.aosabook.org/en/llvm.html)