# Definitions

`def` is the only way of global binding in M. All other forms of global binding are defined as macros, which will be explained later.

`def` takes in two arguments: the name of the definition and the value. If it is not given a second argument, it defines it as nil instead.

```
>(def a 2)
>(def b 3)
>(+ a b)
5
>(def n)
>n
nil
>(def n (cons 1 n))
>n
[1]
```

`def` is also used to define functions by passing in a lambda.

```
>(def add
>  (lambda (x y)
>    (+ x y)))
>(add 2 3)
5
>(def nil? (= nil))
>(nil? 1)
false
```