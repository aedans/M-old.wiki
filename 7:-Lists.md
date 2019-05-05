# Lists

Lists are one of the fundamental data structures of M. Lists in M are linked lists, either the empty list (`nil`) or an element and another list. All lists are terminated with nil. 

The `cons` function creates a linked list from an element and a list. `car` returns the first element of the list, and `cdr` returns the rest.

```
>(cons 1 (cons 2 (cons 3 nil)))
[1, 2, 3]
>(car "abcde")
a
>(cdr "abcde")
[b, c, d, e]
```

There are several primitive operations for creating lists.

Quote creates a literal list.

```
>'(1 2 3)
[1, 2, 3]
```

Backtick creates a literal list that can be partially evaluated, Comma evaluates an expression and puts it in the list, and tilde evaluates an expression and adds it to the list.

```
>`(1 2 ,(+ 1 2))
[1, 2, 3]
>`(1 2 ~'(3 4 5))
[1, 2, 3, 4, 5]
```

