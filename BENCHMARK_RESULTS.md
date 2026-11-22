# Benchmark Results

*Generated automatically from criterion benchmark results*

## Addition Performance

| Library | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit |
|---------|---------|---------|---------|---------|---------|
| **malachite** | 10 ns | 64 ns | 22 ns | - | - |
| **nail** | 1 ns | 2 ns | 4 ns | 6 ns | 16 ns |
| **num-bigint** | 63 ns | 65 ns | 23 ns | - | - |
| **rug-gmp** | 2 ns | 2 ns | 2 ns | - | - |

### Addition Performance Summary

- **64-bit**: Fastest is **nail** (1 ns)
- **128-bit**: Fastest is **rug-gmp** (2 ns)
- **256-bit**: Fastest is **rug-gmp** (2 ns)
- **512-bit**: Fastest is **nail** (6 ns)
- **1024-bit**: Fastest is **nail** (16 ns)

## Multiplication Performance

| Library | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit |
|---------|---------|---------|---------|---------|---------|
| **malachite** | 11 ns | 31 ns | 42 ns | - | - |
| **nail** | 1 ns | 2 ns | 5 ns | 44 ns | 190 ns |
| **num-bigint** | 62 ns | 30 ns | 44 ns | - | - |
| **rug-gmp** | 2 ns | 2 ns | 2 ns | - | - |

### Multiplication Performance Summary

- **64-bit**: Fastest is **nail** (1 ns)
- **128-bit**: Fastest is **rug-gmp** (2 ns)
- **256-bit**: Fastest is **rug-gmp** (2 ns)
- **512-bit**: Fastest is **nail** (44 ns)
- **1024-bit**: Fastest is **nail** (190 ns)


