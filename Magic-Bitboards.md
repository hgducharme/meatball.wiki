# Why use magic bitboards?

Magic bitboards speed up the process of determining the valid attacks for a sliding piece (rook, bishop, and queen) on some square. The increase in speed comes from pre-computing the valid attack sets for each sliding piece on each square, as opposed to calculating the attack set on the fly every time. These pre-computed attack sets are stored in a hash table and are indexed as needed.
# Nomenclature

| Term                      | Symbol | Description                                                                                                                                        |
| ------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Universal blocker set** | $U$    | the bitboard representing all of the squares in the piece's attack ray that could potentially block the piece from moving to the edge of the board |
| **Blocker variation**     | $B$    | a bitboard that represents a subset/variation/permutation of the universal blocker set                                                             |
| **Attack board**          | $A$    | a bitboard representing the sliding piece's available attacks given some blocker variation                                                         |
| **Magic number**          | $m$    | a random 64 bit integer                                                                                                                            |
# Theory

We aim to create a database such that, given a state of the board, we can quickly look up the legal attacks for a sliding piece $P \in \{ \text{bishop}, \text{rook} \}$. Without loss of generality, we can safely ignore the queen as a sliding piece since the queen's legal attacks are simply the union of the bishop's and rook's legal attacks.

Allow $P$ to be on a square $S$. The universal blocker set ${}^P U^{S}$ for $P$ on $S$ is defined as the bitboard with all squares that could prevent $P$ from legally moving to the edge of the board set to one. Define the norm operator $\Vert \cdot \Vert$ on a bitboard operand to be the number of set bits in the bitboard. It can be shown that there are $2^n$ unique blocker variations for ${}^P U^{S}$ where $n = \Vert {}^P U^{S} \Vert$. Let ${}^P B^{S}_i \subseteq {}^P U^{S}$ for $i \in [1, 2^n]$ denote a blocker variation for $P$ on $S$. This blocker variation will act as the key to the attack database.

Since ${}^P B^{S}_i$ is a 64-bit integer and we must store $2^n$ entries for every $P$ on every $S$, it is desirable to reduce the memory requirements by hashing ${}^P B^{S}_i$ into an integer with as few bits as possible. We define the [surjective](https://en.wikipedia.org/wiki/Surjective_function) [hash function](https://en.wikipedia.org/wiki/Hash_function) $H$ as

$$
H({}^P B^S_i) = ({}^P B^S_i \cdot {}^P m^S) \gg (64 - \Vert {}^P U^S \Vert)
$$

where $\gg$ denotes the bitwise right shift operator, and ${}^P m^S$ is the chosen "magic" number for $P$ on $S$. The "magic" number is a random 64-bit integer selected in order to ensure perfect hashing. The goal of a magic number is such that when it is multiplied against a blocker variation, it maps the scattered placement of occupied bits into a consecutive ordering in the most significant bit positions of the product.

For example, consider a bishop on B1. The following image shows the effect the magic number has on the universal blocker set, and why it is desirable to right shift the product by $64 - \Vert {}^P U^S \Vert$, effectively turning a 47-bit integer into a 5-bit integer to be used as the index to the database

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

1. Turn the state of the board into a bitboard, this becomes a **blocker variation** for $P$ on $S$, which is the key to the database
2. Multiply the **blocker variation** by the designated magic number for $P$ on $S$. This is the first part in the hashing process for turning the key into a hashed index which can access the hash table
3. Right shift the product of (2) by the number of set bits in the **blocker variation**. This is the second (and last) part of the hashing process for turning the key into a hashed index which can access the hash table
4. Use the resulting key to access the pre-computed attack table
# An example

Consider a rook on A1, then the **universal blocker set** ${}^R U^{A1}$ is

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

Note that the **universal blocker set** does not include the edges of the board because the occupancy of a square on the edge of the board does not affect the sliding piece's ability to attack that square.

There are $2^{12} = 4096$ unique **blocker variations** for a rook on A1. Three possible **blocker variations** ${}^R B^{A1}_1$, ${}^R B^{A1}_2$, ${}^R B^{A1}_3$ for a rook on A1 include the following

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

Notice that we only care about the first set bit in each direction, so all of these **blocker variations** can be reduced to the **blocker variation** ${}^R B^{A1}_4$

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

We hope that by indexing the rook attack database with this **blocker variation** we get the following **attack board** ${}^R A^{A1}_1$ in return:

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

We now turn to the construction of the attack database. The database should have space allocated for all **blocker variations** to be used as a key. $n = 12$ happens to be the maximum amount of possible blocker squares for a rook on any given square, so we can (inefficiently) create a database that holds $2^{12} = 4096$ entries for each square. That is, we create the database `rookAttacks[64][4096]` which should require $\approx$ 2.1 MB of memory.

$$
\begin{aligned}
(4096 \ \text{blocker configurations}) \cdot (64 \ \text{bits}/\text{blocker configuration}) \cdot (64 \ \text{squares}) &= 16,777,216 \ \text{bits} \\
&= 2,097,152 \ \text{bytes} \\
&\approx 2.1 \ \text{MB}
\end{aligned}
$$

A more efficient database would allocate only the necessary amount of space for the amount of **blocker variations** for each square. This is precisely the discussion between [fixed size](https://www.chessprogramming.org/Magic_Bitboards#Plain) and ["fancy"](https://www.chessprogramming.org/Magic_Bitboards#Fancy) magic bitboards. A rook has $2^{11} = 2048$ unique **blocker variations** on square B1 and $2^{10} = 1024$ unique **blocker variations** on square A4. Therefore, an efficient 2D database would be structured such that `rookAttacks[0]` has $2^{12} = 4096$ entries for square A1, `rookAttacks[1]` has $2^{11} = 2048$ entries for square B1, and `rookAttacks[24]` has $2^{10} = 1024$ entries for square A4.

To index the attack database we must pass the **blocker variation** ${}^R B^{A1}_4$ from above through the hash function

$$
H({}^R B^{A1}_4) = ({}^R B^{A1}_4 \cdot {}^R m^{A1}) \gg (64 - \Vert {}^R U^{A1} \Vert)
$$

To see how to find and choose the magic number ${}^R m^{A1}$, see the section [how to search for magic numbers](#how-to-search-for-magic-numbers).
# How to search for magic numbers

The brute force way for finding magic numbers that give perfect hashing for a piece $P$ on a square $S$ is given below. 

NOTE: steps 2 and 5.1.1 relate to the construction of the database, and **only one option should be chosen.** That is, implement step 2 for a [fixed size](https://www.chessprogramming.org/Magic_Bitboards#Plain) attack database, and implement step 5.1.1 if you desire a database with more efficient space allocation, called a ["fancy"](https://www.chessprogramming.org/Magic_Bitboards#Fancy) attack database. **You should not implement both steps.**

1. For a piece $P$, iterate over every square $S$
2. (option A: fixed size database) Allocate space for the attack database with $2^{\alpha}$ entries for this $S$, where $\alpha = \text{max} \left( \Vert {}^P U^{A1} \Vert, \ \Vert {}^P U^{B1} \Vert, \ ..., \ \Vert {}^P U^{H8} \Vert \right)$ is the maximum number of set bits out of all of the universal blocker sets for this $P$ on this $S$
3. Calculate all the unique blocker variations from the universal blocker set for this $P$ on this $S$
4. Calculate all the attack boards for each blocker variation
5. Set up either a for loop with a specified amount of attempts or a while loop that will continue to search for a valid magic number until one is found
	1. Iterate over all the unique blocker variations
		1. (option B: fancy database) Allocate space for the attack database with $2^n$ entries for this square, where $n = \Vert {}^P U^S \Vert$ is the number of set bits in the universal blocker set for this $P$ on this $S$
		2. Generate a random 64-bit integer, this is our magic number ${}^P m^{S}$
		3. Pass the current blocker variation through the hash function to generate the hashed index $H({}^P B^S_i)$
		4. If the database slot is empty for this index, then store the attack board. Otherwise, if there is already an entry that is different than the attack board we are trying to store, then this magic number is invalid and we must restart at step 5.1.2
	2. If the loop over the blocker variations ends with no collisions, then we found a valid magic number ${}^P m^{S}$ for $P$ on $S$. Collisions indicate that when the magic number is used in the hash function, it produces the same hashed index as a different magic number, so we search for a new one since the goal here is perfect hashing
# Resources
- [Chess programming wiki](https://www.chessprogramming.org/Magic_Bitboards)
- [This blog post](https://rhysre.net/fast-chess-move-generation-with-magic-bitboards.html)
- [A second blog post](https://analog-hors.github.io/site/magic-bitboards/)
- [Another blog post](http://vicki-chess.blogspot.com/2013/04/magics.html)