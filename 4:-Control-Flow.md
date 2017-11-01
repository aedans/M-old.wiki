# Control Flow

Due to M's minimal nature, there is only one form of control flow: `if`. All other forms of control flow are defined as macros, which will be explained later.

`if` takes in three arguments: a Boolean and two other arguments. It evaluates the first if the Boolean is true, and the other if the Boolean is false.

Not passing the third argument evaluates to nil if false.

```
>(if true 'y 'n)
y
>(if false 'y' n')
n
>(if true 'y)
y
(if false 'y)
nil
```
