# Why use magic bitboards?

Magic bitboards speed up the process of determining the valid attacks for a sliding piece (rook, bishop, and queen) on some square. The increase in speed comes from pre-computing the valid attack sets for each sliding piece on each square, as opposed to calculating the attack set on the fly every time. These pre-computed attack sets are stored in a hash table and are indexed as needed.
# Nomenclature

| Term                     | Other commonly used terms                                                            | Symbol | Description                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Relevant blocker set** | universal blocker set, relevant occupancy set, relevant occupancy bits, blocker mask | $U$    | the bitboard representing all of the squares in the piece's attack ray that could potentially block the piece from moving to the edge of the board |
| **Blocker variation**    | masked blockers                                                                      | $B$    | a bitboard that represents a subset of the relevant occupancy set                                                                                  |
| **Attack board**         |                                                                                      | $A$    | a bitboard representing the sliding piece's available attacks given some blocker variation                                                         |
| **Magic number**         |                                                                                      | $m$    | a random 64 bit integer                                                                                                                            |
# Theory

We aim to create a database such that given a state of the board we can quickly look up the legal attacks for a sliding piece $P \in \{ \text{bishop}, \text{rook} \}$. Without loss of generality, we can safely ignore the queen as a sliding piece since the queen's legal attacks are simply the union of the bishop's and rook's legal attacks.

Allow $P$ to be on a square $S$. The universal blocker set ${}^P U^{S}$ for $P$ on $S$ is defined as the bitboard with all squares that could prevent $P$ from legally moving to the edge of the board set to one. Define the norm operator $\Vert \cdot \Vert$ on a bitboard operand to be the number of set bits in the bitboard. Then there are $2^n$ unique blocker variations for ${}^P U^{S}$ where $n = \Vert {}^P U^{S} \Vert$. Let ${}^P B^{S}_i \subseteq {}^P U^{S}$ denote a unique blocker variation with $i \in [1, 2^n]$. ${}^P B^{S}_i$ will act as the key to the attack database.

Since ${}^P B^{S}_i$ is a 64-bit integer and we must store $2^n$ entries for every $P$ on every $S$, it is desirable to reduce the memory requirements by hashing ${}^P B^{S}_i$ into an integer with as minimal amount of bits as possible. We define the [surjective](https://en.wikipedia.org/wiki/Surjective_function) [hash function](https://en.wikipedia.org/wiki/Hash_function) $H$ as

$$
H({}^P B^S_i) = ({}^P B^S_i \cdot {}^P m^S) \gg (64 - \Vert {}^P B^S_i \Vert)
$$

where $\gg$ denotes the bitwise right shift operator, and ${}^P m^S$ is the chosen "magic" number for $P$ on $S$. The "magic" number is a random 64-bit integer selected in order to ensure perfect hashing. The goal of a magic number is such that when it is multiplied against a blocker variation, it maps the scattered placement of occupied bits into a consecutive ordering in the most significant bit positions of the product.

For example, consider a bishop on B1:

```
                                          any consecutive
universal blocker                         combination of
set for bishop on      magic number       the masked bits
b1,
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
# Algorithm

Consider a slider piece $P$ on a square $S$, then the following algorithm will produce the attack board given some blocker variation:

1. Turn the state of the board into a binary integer, this becomes the **unique blocker variation** for $P$ on $S$, which is the key to the database
2. Multiply the **unique blocker variation** by the designated magic number for $P$ on $S$. This is the first part in the hashing process for turning the key into a hashed index which can access the hash table
3. Right shift the product of (2) by the number of bits set in the **unique blocker variation**. This is the second (and last) part of the hashing process for turning the key into a hashed index which can access the hash table
4. Use the resulting key to access the pre-computed attack table
# An example

Consider a rook on A1, then the **relevant blocker set** ${}^R B^{A1}$ is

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

Note that the **relevant blocker set** does not include the edges of the board because the occupancy of a square on the edge of the board does not affect the sliding piece's ability to attack that square.

There are $2^{12} = 4096$ unique **blocker variations** for a rook on A1. In general, there are $2^n$ unique **blocker variations** for a piece $P$ on a square $S$, where $n$ is the number of set bits in the **relevant blocker set** ${}^P B^{S}$.

Three possible **blocker variations** ${}^R B^{A1}_1$, ${}^R B^{A1}_2$, ${}^R B^{A1}_3$ for a rook on A1 include the following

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

Notice that we only care about the first set bit in each direction, so all of these **blocker variations** can be reduced to a unique **blocker variation** ${}^R B^{A1}_4$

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

We hope that by indexing the rook attack database with this unique **blocker variation** we get the following **attack board** ${}^R A^{A1}_1$ in return:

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

$n = 12$ happens to be the maximum amount of possible blocker squares for a rook on any given square, so we can (inefficiently) create a database that holds 4096 entries for each square. That is, we create the database `rookAttacks[64][4096]` which should require $\approx$ 2.1 MB of memory.

$$
\begin{aligned}
(4096 \ \text{blocker configurations}) \cdot (64 \ \text{bits}/\text{blocker configuration}) \cdot (64 \ \text{squares}) &= 16,777,216 \ \text{bits} \\
&= 2,097,152 \ \text{bytes} \\
&\approx 2.1 \ \text{MB}
\end{aligned}
$$

A more efficient database would allocate only the necessary amount of space for the amount of unique **blocker variations** for each square. A rook has $2^{11} = 2048$ unique **blocker variations** on square B1 and $2^{10} = 1024$ unique **blocker variations** on square A4. Therefore, an efficient 2D database would be structured such that `rookAttacks[0]` has $2^{12} = 4096$ entries for square A1, `rookAttacks[1]` has $2^{11} = 2048$ entries for square B1, and `rookAttacks[24]` has $2^{10} = 1024$ entries for square A4.

To index the attack database we must pass the unique **blocker variation** ${}^R B^{A1}_4$ from above through the hashing function

$$
H({}^R B^{A1}_4) = ({}^R B^{A1}_4 \cdot {}^R m^{A1}) \gg (64 - \Vert {}^R B^{A1}_4 \Vert)
$$

# How to search for magic numbers

The brute force way for finding magic numbers that give perfect hashing for a piece $P$ on a square $S$ is the following:

1. Iterate over each **relevant blocker set** $^P B^{S}$
2. Generate a random 64-bit integer, this is our magic number ${}^P m^{S}$
3. (OPTION FOR INEFFICIENT DATABASE - only choose one) Allocate space for the attack database with $2^n$ entries for each square, where $n = \Vert {}^P B^S \Vert$ is the number of set bits in the ${}^P B^{S}$
4. Generate all the different **unique blocker variations** ${}^P B^{S}_i$  for $i \in [1, 2^n]$ from the **relevant blocker set**
	1. (OPTION FOR EFFICIENT DATABASE - only choose one) Allocate space for the attack database with $2^n$ entries for each square, where $n = \Vert {}^P B^S_i \Vert$ is the number of set bits in ${}^P B^{S}_i$
	2. Calculate the **attack board** ${}^P A^{S}_i$ for the current **unique blocker variation**
	3. Generate the database index $H({}^P B^S_i)$ by passing ${}^P B^{S}_i$ through the hashing function
	4. If the database slot is empty for this index, then store the attack board. Otherwise, if there is already an entry, then generate a new magic number and restart at step 4.3
5. If the loop ends with no collisions, then ${}^P m^{S}$ is a valid magic number for $P$ on $S$. Otherwise, collisions indicate that the magic number produces the same hashed index as a different magic number, and the goal here is perfect hashing
# Resources
- [Chess programming wiki](https://www.chessprogramming.org/Magic_Bitboards)
- [This blog post](https://rhysre.net/fast-chess-move-generation-with-magic-bitboards.html)
- [A second blog post](https://analog-hors.github.io/site/magic-bitboards/)
- [Another blog post](http://vicki-chess.blogspot.com/2013/04/magics.html)