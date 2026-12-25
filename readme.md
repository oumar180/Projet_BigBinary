# BigBinary

A C library for arithmetic on big binary integers, without relying on the native number types. A number can have as many bits as memory allows.

Team project, written to learn how numbers are represented, how memory is managed and how arithmetic works bit by bit.

## Status

| Phase | Content | State |
|---|---|---|
| 1 | creation from a string, display, comparison, addition, subtraction, multiplication | works |
| 2 | modulo, greatest common divisor, modular exponentiation | written, **known bug in the modulo** |
| 3 | simplified RSA encryption and decryption | written, depends on phase 2 |

**Known bug:** `BigBinary_mod` compares numbers that still carry leading zeros, so the remainder is wrong. The greatest common divisor then never ends, and the demo program stops responding during phase 2.

Subtraction expects the first number to be at least as large as the second.

```
A = 1011
B = 110
A + B = 10001
A - B = 0101
A * B = 1000010
```

## Build and run

From a terminal:

```bash
gcc -std=c11 main.c bigbinary.c -o bigbinary
./bigbinary
```

In JetBrains CLion, open the folder, select the `untitled2` target and press Run.

## Structure

| File | Role |
|---|---|
| `bigbinary.h` | the `BigBinary` structure and the function prototypes |
| `bigbinary.c` | the implementation |
| `main.c` | demo program for the three phases |

```c
typedef struct {
    int *Tdigits; // array of bits (0 or 1), most significant first
    int Taille;   // number of bits
    int Signe;    // +1, 0 or -1
} BigBinary;
```

Bits are stored in dynamic arrays. `libereBigBinary` frees a number once it is no longer needed.

Names and comments in the code are in French: *Taille* is the size, *Signe* the sign, *PGCD* the greatest common divisor.

## Next steps

- fix the modulo, then check the greatest common divisor and RSA against known values;
- replace the simplified RSA example with real key generation;
- add automated tests.

## Built with

C11, CMake, JetBrains CLion and MinGW on Windows 11.
