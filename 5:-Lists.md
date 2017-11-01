# Lists

Lists in M are linked lists. The `cons` function creates a linked list from an element and a list. `car` returns the first element of the list, and `cdr` returns the rest. `nil` is the empty list, and is the terminator for all lists.

```
>(cons 1 (cons 2 (cons 3 nil)))
[1, 2, 3]
>(car "abcde")
a
>(cdr "abcde")
[b, c, d, e]
```
