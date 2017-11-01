M is a minimal lisp inspired by Scheme and Common Lisp. It is written almost entirely in Kotlin using almost no libraries, and is less than 2000 lines of code. It contains both a REPL and an interpreter. 

Despite being interpreted, dynamic, curried, and stack-safe, it is still very fast; Fibonacci is about 2.25x faster than an identical Python implementation, and the interpreter takes only a few seconds to load 1 million lines of code.

