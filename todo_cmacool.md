# CMACOOL's Planned Work
---

* Extend Village
* Build some mid-sized, complete houses underground at random locations. To do this quickly, you **COULD**:

```
/tp some_random_x 0 some_random_z 
/fill ~-32 ~-6 ~-8 ~32 ~6 ~8 air
```

* As these two commands would instantly teleport you to a random position deep underground, then hollow out a large cavern for your use. WorlEdit's `//set blockname` command would make it easy to slap up walls,floors,ceilings. We need a lot of these, and for each please run:

```
/warp set condo123
```

Where `123` is replaced with the number of current condo warps + 1, which can be found by:

```
/warp list
```

or with a simple tab completion.