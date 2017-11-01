# Fundamental Forms

```
(def <identifier> <expression>?)
```

Evaluates to Unit.
Defines a global variable with name identifier and value expression.
Identifier must be an atom.
If there is no expression, defines identifier as nil. 
Identifiers defined as nil can be redefined later.

```
(lambda (<identifier>+) <expression>+)
```

Evaluates to an anonymous function which evaluates each expression.
Each identifier is bound locally when the function is called.
The return value of the function is equal to the return value of the last expression.

Lambdas are curried; (lambda (x y) (+ x y)) is expanded to (lambda (x) (lambda (y) (+ x y))).
Closures are supported.

```
(if <condition> <then> <else>?)
```

If condition is true, evaluates to then, otherwise evaluates to else.
If there is no else, and condition is false, evaluates to nil instead.

```
(do <expression>+)
```

Evaluates to the last expression.
Each expression is evaluated sequentially.

```
'(<expression>+)
```

Evaluates to a list of each expression.

```
`(<expression>+)
```

Evaluates to a list of each expression.

Each expression in the list preceded with a comma will be evaluated and put into to the list.

Each expression in the list preceded by a tilde will be evaluated and merged into the list.
