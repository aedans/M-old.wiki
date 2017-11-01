# Basics

First, `(include std)` to use functions like `println`.

### Hello, world!

```
>(println stdout "Hello, world!")
Hello, world!
```

`println` is a function that takes in an output stream and writes a string. `stdout` is the standard output.

### Arithmetic

```
>(+i 2 3)
5
>(*f 2 3)
6.0
```

M supports `+`, `-`, `*`, `/`, and `%`, with overloads for ints (`i`), longs (`l`), floats (`f`), and doubles (`d`). 
The standard library aliases + to +i, - to -i, * to *i, etc.

### Logic

```
>(| true false)
true
>(& true false)
false
>(! false)
true
>(= true false)
false
```

`|` is logical or, `&` is logical and, `!` is logical not. `=` checks if two values are equal.

### Do

Do allows you to combine multiple expressions into one. It always evaluates to the last expression

```
>(do
>  1
>  2)
2
>(do
   (println stdout "Hello, ")
   (println stdout "world!"))
Hello, world!
```
