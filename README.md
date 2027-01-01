# Ariadne Tree

[![Format](https://github.com/ariadne-cps/tree/actions/workflows/format.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/format.yml)
[![macOS Status](https://github.com/ariadne-cps/tree/actions/workflows/macos.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/macos.yml)
[![Ubuntu Status](https://github.com/ariadne-cps/tree/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/ubuntu.yml)
[![Windows Status](https://github.com/ariadne-cps/tree/actions/workflows/win.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/win.yml)
[![Sanitizers Status](https://github.com/ariadne-cps/tree/actions/workflows/sanitizers.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/sanitizers.yml)
[![Coverage Status](https://github.com/ariadne-cps/tree/actions/workflows/coverage.yml/badge.svg)](https://github.com/ariadne-cps/tree/actions/workflows/coverage.yml)
[![codecov](https://codecov.io/gh/ariadne-cps/tree/branch/main/graph/badge.svg)](https://codecov.io/gh/ariadne-cps/tree)

Ariadne Tree is the standalone C++20 layer for reusable tree data structures in Ariadne. It provides owning binary trees for Boolean membership of binary paths and generic n-ary derivation trees for application-defined objects and metadata, independently of the domains that consume them.

Although independently maintained and usable, this repository is also part of the [Ariadne repository structure](https://github.com/ariadne-cps/ariadne/blob/main/doc/structure.md).

## Features

- Owning binary trees with enabled and disabled leaves, prefix membership and insertion, refinement, recombination and set operations.
- Structural equality, deep copying and serialization of binary tree shape and leaf values.
- Bounded internal fork/join recombination using the shared ThreadManager. Binary trees are not synchronized containers; borrowed child pointers may be invalidated by mutation.
- Generic derivation trees with ordered children, tree-qualified generation-checked IDs, stable payload references across insertion, ancestry and descendant queries, pruning and regrowth.
- Move-only payloads and tree moves; derivation-tree recombination and reparenting are not implemented.
- Optional Python bindings and installed-library C++ and Python tutorials.

See the [binary tree design](doc/binary_tree_design.md) and [derivation tree design](doc/derivation_tree_design.md) for precise semantics, ownership and lifetime guarantees.

## Dependencies

- A C++20 compiler, CMake and Git are required.
- [Ariadne Foundation](https://github.com/ariadne-cps/foundation) and [Ariadne Threading](https://github.com/ariadne-cps/threading) are direct production dependencies; Foundation provides Utility transitively.
- [Ariadne Build](https://github.com/ariadne-cps/build) provides the shared CMake infrastructure.
- [Ariadne Testing](https://github.com/ariadne-cps/testing) and [Ariadne Benchmarking](https://github.com/ariadne-cps/benchmarking) are development dependencies, not production library dependencies.
- Python 3.11 or later with development headers is required for optional Python bindings.
- Doxygen is optional for API documentation; Python 3, BibTeX and Perl are required for citations.

## Build

```bash
git clone https://github.com/ariadne-cps/tree.git
cd tree
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --parallel --target ariadne-tree bindings
cmake --install build-release --prefix install
```

For a C++-only build, configure with `-DBUILD_PYTHON_BINDINGS=OFF` and build the `ariadne-tree` target. CMake initializes the pinned dependencies needed by the selected targets; recursive submodule cloning is unnecessary.

See the [installed-library tutorial](tutorial/README) for C++ and Python examples and the [development guide](doc/development.md) for testing, documentation, sanitizers and manual benchmarks.

Generate the hierarchical documentation with:

```bash
cmake -S . -B build-docs -DBUILD_PYTHON_BINDINGS=OFF -DDOXYFILE_LATEX=OFF
cmake --build build-docs --target doc-html
```

Open `build-docs/docs/html/index.html` and select **Manuals** to access
Foundation's mathematical background alongside the Tree API reference.
The catalogue follows the configured functional dependency graph. Historical
chapters are not current API specifications.

## Scientific methods and attribution

To the best of our knowledge and ability, the methods employed by Tree and their origins in the literature are documented in the relevant Doxygen source and public-header documentation. References to standard tree traversal techniques are distinguished from Ariadne-specific representation, ownership and reduction policies. The bibliography is maintained in `doc/references.bib`.

## Contribution guidelines

If you would like to contribute to Ariadne Tree, please contact the developer:

- Luca Geretti <luca.geretti@univr.it>
