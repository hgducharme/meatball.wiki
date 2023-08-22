# Why use magic bitboards?

Magic bitboards are used to make attack lookups for a sliding piece faster. It involves precomputing all the possible attack sets 

> The basic idea behind magic bitboards is quite simple. Instead of manually calculating sliding piece attack sets as needed, we precalculate all possible attack sets on all squares, for all possible sets of blockers (on the appropriate rank/file or diagonals). We then store the attack sets in a hash table and look them up as needed.

# Nomenclature

| Term              | Symbol | Description                                                                                                                                                                                                               | Other commonly used terms                       |     |     |
| ----------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | --- | --- |
| Blocker mask      | b      | the bitboard representing all of the squares in the piece's attack ray that could potentially block the piece from moving. For example, the relevant occupancy set for a rook on A1 would be the squares A2-A7 and B1-G1. | relevant occupancy set, relevant occupancy bits |     |     |
| Blocker variation | bv     | a bitboard that represents a subset of the relevant occupancy set                                                                                                                                                         | masked blockers                                 |     |     |
| Attack board      | ab     | a bitboard representing the sliding piece's available attacks given some blocker variation                                                                                                                                |                                                 |     |     |
| Magic number      | mn     | a random 64 bit integer                                                                                                                                                                                                   |                                                 |     |     |
|                   |        |                                                                                                                                                                                                                           |                                                 |     |     |


# Algorithm

Consider a slider piece $P$ on a square $S$, then the following algorithm will generate the attack database for $P$:

1. Generate all possible blocker variations for $P$ on $S$. In general, there are $2^n$ unique possible blocker variations for a relevant occupancy set, where $n$ is the number of set bits in the relevant occupancy set. Each blocker variation is a key to hash table, where the value returned will be the attack set for $P$ on $S$ for the respective blocker variation.
2. Multiply all $2^n$ blocker variations by the designated magic number for $P$ on $S$. This is the first part in the hashing process for turning the key into a hashed index which can access the hash table.
3. Right shift the product of (2) by the number of bits set in the respective blocker variation. This is the second (and last) part of the hashing process for turning the key (the blocker variation) into a hashed index which can access the hash table.
4. Use the resulting key to access the pre-computer attack table.

# What are "magic numbers"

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
. . . . E . . .   *  . 1 . . . . . .  =  . . garbage . .   >> (64 - 5)
. . . D . . . .      . 1 . . . . . .     . . . . . . . .
. . C . . . . .      . . . . . . . .     . . . . . . . .
. . . . . . . .      . . . . . . . .     . . . . . . . .
```

# An example

Consider a rook on A1, then the **blocker mask** ${}^RB^{A1}$ is:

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

In general, there are $2^N$ possible blocker configurations for a piece $p$ on a square $s$, where $N$ is the number of set bits in the **blocker mask** ${}^p B^{s}$. In this case, there are $2^{12} = 4096$ unique blocker configurations for a rook on A1.

Three possible blocker configurations for a rook on A1 ${}^R B^{A1}_1$, ${}^R B^{A1}_2$, ${}^R B^{A1}_3$ are:

```
0 0 0 0 0 0 0 0    1 0 0 0 0 0 0 0    1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0    1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0    1 0 0 0 0 0 0 0    1 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0    0 0 0 0 0 0 0 0
0 0 0 1 1 1 1 0    0 0 0 1 0 0 0 1    0 0 0 1 0 0 0 0
```

Notice that we only care about the first set bit in each direction, so all of these blocker configurations can be reduced to a **unique blocker configuration** ${}^R B^{A1}_4$

```
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 1 0 0 0 0
```

This **unique blocker configuration** should give us the **attack board** ${}^R A^{A1}_1$

```
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0
0 1 1 1 0 0 0 0
```

Given some blocker configuration ${}^R B^{A1}_i$ for a rook on A1, we desire to lookup the respective **attack board** ${}^R A^{A1}_i$. In this example we need to store $2^{12} = 4096$ entries, where 12 happens to be the most potential amount of set bits for any given position of a rook. So we create a database `rookAttacks[64][4096]` which should take up about 2.1 MB of memory.

```
(4096 blocker configurations) * (64 bits/blocker configuration) * (64 squares) = 16,777,216 bits ~= 2.1 MB
``` 

To store this attack board, we multiply all the unique blocker configurations ${}^R B^{A1}_j$ for $j \in [1, 4096]$ by a magic number ${}^Rm^{A1}$ specific to a rook on A1 and then hash the product using the following formula. This becomes our index to the database.

```math
({}^R B^{A1}_j \cdot {}^R m^{A1}) >> (64 - \Vert {}^R B^{A1}_j \cdot {}^R m^{A1} \Vert)
```

where $>>$ is the right shift operator and $\Vert x \Vert$ denotes the number of set bits in a binary number $x$.


# Finding magic numbers and creating the attack database

The brute force way for finding magic numbers that give perfect hashing for a piece `s` on square `s` is the following:

1. Iterate over each blocker mask $^p B^{s}$
2. Generate a random 64-bit integer, denoted the "magic" number ${}^p m^{s}$
3. Create a database with $2^N$ entries where $N$ is the number of set bits in the blocker mask ${}^p B^{s}$
4. Generate all the different blocker configurations ${}^p B^{s}_j$ for $j \in [1, 2^N]$ from the blocker mask

   1. Calculate the attack board for the current blocker configuration

   2. Generate the database index by multiplying the blocker configuration by the magic number and then right shifting the product by the number of set bits in the blocker mask

   3. If the database slot is empty for this index, then store the attack board. Otherwise, if there is already an entry, then generate a new magic number and restart at step 6.

5. If the loop ends with no clashes, then this is a valid magic number for the piece $p$ on square $s$

# Resources
- [Chess programming wiki](https://www.chessprogramming.org/Magic_Bitboards)
- [This blog post](https://rhysre.net/fast-chess-move-generation-with-magic-bitboards.html)
- [A second blog post](https://analog-hors.github.io/site/magic-bitboards/)
- [Another blog post](http://vicki-chess.blogspot.com/2013/04/magics.html)