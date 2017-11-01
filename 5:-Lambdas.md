# Lambdas

`lambda` is the only form of variable binding in M. All other forms of variable binding are defined as macros, which will be explained later.

`lambda` takes in two arguments: a list of variable names and an expression. It creates a function that evaluates the expression with the variables bound to their respective arguments.

```
>(lambda (x) x)
(Any) -> Any
>((lambda (x y) (+ x y)) 2 3)
5
```

Functions in M can only have one argument. Because of this, `(lambda (x y) ...)` is transformed into `(lambda (x) (lambda (y) ...))`, and `(+ 2 3)` is transformed into `((+ 2) 3)`. 

```
>+
(Int) -> (Int) -> Int
>(+ 1)
(Int) -> Int
```

If a function is invoked with no arguments, it is passed nil instead.

```
>((lambda (x) x))
nil
```
