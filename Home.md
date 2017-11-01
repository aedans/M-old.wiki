M is a minimal lisp inspired by Scheme and Common Lisp. It is written almost entirely in Kotlin using almost no libraries, and is less than 2000 lines of code. It contains both a REPL and an interpreter. 

Despite being interpreted, dynamic, curried, and stack-safe, it is still very fast; Fibonacci is about 2.25x faster than an identical Python implementation, and the interpreter takes only a few seconds to load 1 million lines of code. Due to its minimalism, it lacks many data structures that are expected in today's programming languages, but it provides a simple facility for extending its current api without having to modify its internals.

The compiler is almost entirely undocumented, but this wiki contains a tutorial on building, running, and using M.

[Click Here](https://github.com/aedans/M/wiki/1:-Building) to begin.