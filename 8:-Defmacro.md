# Defmacro

Macros allow modification of code at compile time. `defmacro` is the only way of global binding in M. All other forms of global binding are defined as macros.

All M code can be represented as lists. Macros operate on these lists before the program is run in order to generate and transform code.

`defmacro` takes in two arguments: the name of the macro and a function to operate on it. The function should take in a list and return a new list. 

```
>(defmacro proc
>  (lambda (x)
>   `(lambda (_) ~x)))
>((proc (println stdout "Hello, world!")))
Hello, world!
>(defmacro list
>  (lambda (x)
>    (if (nil? x)
>      nil
>      `(cons ,(car x) (list ~(cdr x))))))
>(list 1 2 3)
[1, 2, 3]
```

`macroexpand` is a utility that expands all macros without evaluating the expression.

```
>(macroexpand ((proc (println stdout "Hello, world!"))))
((lambda (_) (println stdout "Hello, world!")))
>(macroexpand (list 1 2 3))
(cons 1 (cons 2 (cons 3 nil)))
```
