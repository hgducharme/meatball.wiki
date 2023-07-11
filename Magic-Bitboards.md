
## Magic bitboards

### Process

1. Create the bitmask representing the squares that could block the current piece from moving. Commonly called the relevant occupancy bits, or the relevant occupancy set. For example, for a rook on A1, the relevant occupancy set would be the squares A2-A7 and B1-G1. They is the key to the hash map.
2. Generate the index that will be used to lookup the piece's attack set for a given blocking configuration. To do this, multiply the relevant occupancy bitmask by a "magic number" (see below for finding magic numbers)
3. Hash the index to reduce the size of the tables. To do this, right shift the resulting product by `64 - n` bits, where `n` is the number of bits in the resulting product `i`.
4. Use the index `i` generated in step 3 to access a pre-initialized move database

### What are "magic numbers"

The goal of a magic number is such that when it is multiplied against an occupancy mask, it maps the scattered placement of occupied bits into a consecutive ordering in the most significant bit positions. This function, which maps the relevant occupancy set to a range of attack-sets per square, is [surjective](https://en.wikipedia.org/wiki/Surjective_function). The equation is:

```
index = (occupancy set * magic number) >> (64 - number of bits in occupancy set)
```

For example, consider a bishop on B1:

```
                                          any consecutive
relevant occupancy                        combination of
for bishop on b1,     magic number        the masked bits
5 bits
. . . . . . . .      . . . . . . . .     . . .[C D E F G]
. . . . . . . .      . 1 . . . . . .     . . . . . . . .
. . . . . . G .      . 1 . . . . . .     . . . . . . . .
. . . . . F . .      . 1 . . . . . .     . . . . . . . .
. . . . E . . .   *  . 1 . . . . . .  =  . . garbage . .   >> (64- 5)
. . . D . . . .      . 1 . . . . . .     . . . . . . . .
. . C . . . . .      . . . . . . . .     . . . . . . . .
. . . . . . . .      . . . . . . . .     . . . . . . . .
```

### An example

Consider a rook on A1, then the *relevant occupancy mask*, or the *potential blocker squares* are:

```
0 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
0 1 1 1 1 1 1 0
```

### Finding magic numbers

## Resources
- [Chess programming wiki](https://www.chessprogramming.org/Magic_Bitboards)
- [This blog post](https://rhysre.net/fast-chess-move-generation-with-magic-bitboards.html)
- [A second blog post](https://analog-hors.github.io/site/magic-bitboards/)