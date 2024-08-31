# Getting Started

If you would like to build Stockfish yourself, here are the steps to follow:

1. Install GNU compatible compiler and GNU Make. Check [the minimum requirements](#requirements) to build Stockfish.

2. Run `make` command in "src" directory:

```sh
make -j build
```
or if you prefer Clang/LLVM,
```sh
make -j build CXX=clang++
```

3. Run `./stockfish bench`, check if the number of "Nodes searched" matches to the commit description.

## Requirements

* POSIX compatible shell
* GNU Make 2.0 or above
* GNU compatible compilers
  * GCC (g++) X or above
  * Clang/LLVM X or above

# Advanced Usages

## Profile-guided Optimization (PGO)

## Architecture Presets

## Cross Compilation

### Android
