M is a minimal lisp inspired by Scheme. It is written in 99% Kotlin using only one library ([kons](https://github.com/aedans/Kons) for efficient cons lists), and is less than 2000 lines of code. It contains both a REPL and an interpreter.

Despite being interpreted, dynamic, curried, and stack-safe, it is still very fast; Fibonacci is about 2.25x faster than an identical Python implementation, and the interpreter takes only a few seconds to parse, resolve, and optimize 1 million lines of code. Due to its minimalism, it lacks many data structures that are expected in today's programming languages, but it provides a simple facility for extending its current api without having to modify its internals.

The compiler is undocumented, but this wiki contains a tutorial on building, running, and using M.

**Note: M has been moved to [m-language](https://github.com/m-language/m-language) which has more features, better documentation, a much faster JIT interpreter + AOT compiler, and an even simpler specification with no built-in functions. This wiki does not reflect that language.**