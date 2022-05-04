# 8.1 If-elif-else
## Python
```
  def f(cond1, a, cond2, b, e):
    if cond1:
      return a
    elif cond2:
      return b
    else:
      return c
```
## EO
```
[xcond1NotCopied xaNotCopied xcond2NotCopied xbNotCopied xeNotCopied] > apply
  [stackUp] > @
    cage > tmp
    xcond1NotCopied' > xcond1
    xaNotCopied' > xa
    xcond2NotCopied' > xcond2
    xbNotCopied' > xb
    xeNotCopied' > xe
    seq > @
      stdout "xf\n"
      xcond1.<
      xa.<
      xcond2.<
      xb.<
      xe.<
      (xcond1).if
        seq
          stackUp.forward (return (xa))
          TRUE
        seq
          (xcond2).if
            seq
              stackUp.forward (return (xb))
              TRUE
            seq
              stackUp.forward (return (xc))
              TRUE
          TRUE
      123

```