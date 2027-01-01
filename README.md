<div align="center">

# Big Numbers Benchmark: Python int vs gmpy2 (mpz, xmpz)

[![Italian Version](https://img.shields.io/badge/README-Italiano-green?style=flat-square)](README.it.md)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white)

</div>

## Overview

This repository contains a comprehensive performance benchmark comparing Python's native arbitrary-precision integers (`int`) against the GNU Multiple Precision Arithmetic Library (GMP) via the `gmpy2` module. 

The objective is to establish exactly when and how to utilize `gmpy2` for large-scale mathematical computations, specifically evaluating the differences between:
1.  **Python int**: Native, immutable.
2.  **gmpy2 mpz**: C-optimized, immutable.
3.  **gmpy2 xmpz**: C-optimized, mutable (allows in-place memory modification).

## Methodology

Every data point is based on 10,000 samples, and the values quoted below are medians. Single multiplications (Test 1) are too short to be timed one by one, so each sample times a batch with `timeit` and divides by the batch size. Tests 2 and 3 time loops inside functions with `time.perf_counter()`, running the three types in random order. The distributions are shown with Kernel Density Estimation (KDE).

The results below were measured on a shared Linux cloud VM (Python 3.13, gmpy2 2.3.2). The VM switched between a faster and a slower state, which gives the curves of Tests 2 and 3 more than one peak. Absolute times will differ on other machines.

## Results

### 1. Single Operation Crossover
Tests the execution time of multiplying two numbers of increasing sizes (from 10 to 100,000 digits). 

![Test 1: Crossover Point](./results/test_1.png)

| Digits | Python int | gmpy2 mpz | int / mpz |
|---:|---:|---:|---:|
| 10 | 49 ns | 45 ns | 1.1x |
| 30 | 37 ns | 30 ns | 1.2x |
| 100 | 182 ns | 84 ns | 2.2x |
| 300 | 1.09 µs | 289 ns | 3.8x |
| 1,000 | 9.23 µs | 1.62 µs | 5.7x |
| 3,000 | 40.5 µs | 6.98 µs | 5.8x |
| 10,000 | 435 µs | 58.5 µs | 7.4x |
| 100,000 | 13.4 ms | 1.16 ms | 11.6x |

**Conclusion:** With operands already converted, `mpz` multiplication was never slower than `int` here. The difference is small up to a few dozen digits and grows with size. The cost of converting between `int` and `mpz` is not measured.

### 2. Accumulation and Memory Stress
Tests a standard `for` loop executing 500,000 simple additions (`+= 1`) starting from zero.

![Test 2: Memory Stress Test](./results/test_2.png)

Medians: `int` 11.9 ms, `xmpz` 14.3 ms, `mpz` 19.9 ms.

**Conclusion:** For simple loops on small values, native `int` is the fastest. Between the GMP types, the mutable `xmpz` is about 1.4x faster than `mpz` because it does not create a new object at each step. Loop overhead is included in all three times.

### 3. Algorithmic Scaling (Iterative Factorial)
Tests the calculation of 20000! using an iterative multiplication loop, where the number grows large but each step multiplies it by a small integer.

![Test 3: Iterative Factorial](./results/test_3.png)

Medians: `xmpz` 27.9 ms, `mpz` 30.3 ms, `int` 75.2 ms.

**Conclusion:** Both GMP types are about 2.5 to 2.7 times faster than `int`. `xmpz` is only about 8% faster than `mpz`. This test multiplies a big number by a small one, so it says nothing about GMP's algorithms for multiplying two big numbers (see Test 1).

## Requirements
**(Windows / macOS / Linux)** Run in a terminal:
```bash
pip install -r requirements.txt
```

This will install the following packages and any related dependency
1.  `gmpy2`
2.  `pandas`
3.  `seaborn`
4.  `matplotlib`

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
