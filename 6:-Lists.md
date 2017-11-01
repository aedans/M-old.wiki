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
