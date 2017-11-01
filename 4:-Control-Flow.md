# Control Flow

Due to M's minimal nature, there is only one way of control flow: `if`. All other forms of control flow are defined as macros, which we will show later.

If takes in three arguments: a Boolean and two other arguments. It evaluates the first if the Boolean is true, and the other if the Boolean is false.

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
