Welcome to the Notakto wiki!

## Basic Usage

```python
from Notakto import Notakto

notakto = Notakto(1)    # one empty 3 x 3 board
notakto.move_optimize() # place an 'X' on board optimally
notakto.move_random()   # place an 'X' on board randomly
notakto.move(0, 0, 1)   # place an 'X' on board 0 index (0, 1)
```

## Result

```
>>> result = notakto.move_optimize()
>>> result
Result(c^2, 0, 1, 1)
>>> print(result)
Current Monoid: c^2
Winning Position? True
Last move was at the 0 board
   |   |
---+---+---
   | X |
---+---+---
   |   |
>>> result.move
(0, 1, 1)
>>> (result.index, result.x, result.y)
(0, 1, 1)
>>> notakto.is_finish()
False
```

## Virtual Move

virtual move won't actually move, just give you the result

```python
notakto.move_optimize(virtual = True)
notakto.move_random(virtual = True)
notakto.move(0, 0, 1, virtual = True)
```