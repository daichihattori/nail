# Benchmark Results

*Generated automatically from criterion benchmark results*

## Addition Performance

| Library | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit |
|---------|---------|---------|---------|---------|---------|
| **malachite** | 8 ns | 53 ns | 22 ns | - | - |
| **nail** | 1 ns | 2 ns | 3 ns | 6 ns | 14 ns |
| **num-bigint** | 57 ns | 59 ns | 21 ns | - | - |
| **rug-gmp** | 2 ns | 2 ns | 2 ns | - | - |

### Addition Performance Summary

- **64-bit**: Fastest is **nail** (1 ns)
- **128-bit**: Fastest is **rug-gmp** (2 ns)
- **256-bit**: Fastest is **rug-gmp** (2 ns)
- **512-bit**: Fastest is **nail** (6 ns)
- **1024-bit**: Fastest is **nail** (14 ns)

## Multiplication Performance

| Library | 64-bit | 128-bit | 256-bit | 512-bit | 1024-bit |
|---------|---------|---------|---------|---------|---------|
| **malachite** | 8 ns | 25 ns | 36 ns | - | - |
| **nail** | 1 ns | 2 ns | 4 ns | 27 ns | 164 ns |
| **num-bigint** | 50 ns | 24 ns | 36 ns | - | - |
| **rug-gmp** | 2 ns | 2 ns | 2 ns | - | - |

### Multiplication Performance Summary

- **64-bit**: Fastest is **nail** (1 ns)
- **128-bit**: Fastest is **rug-gmp** (2 ns)
- **256-bit**: Fastest is **rug-gmp** (2 ns)
- **512-bit**: Fastest is **nail** (27 ns)
- **1024-bit**: Fastest is **nail** (164 ns)


