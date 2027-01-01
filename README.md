# C++ Utility Toolkit | Algorithms & Text Processing

A menu-driven set of small programming exercises exploring string operations, number representation, recursive generation, rule-based puzzles and keyword scanning.

## What it implements

- Split a string using a user-specified delimiter.
- Convert a positive decimal integer to binary and generate binary strings recursively.
- Explore the bear-counting logic puzzle.
- Scan a text file for weighted phishing-related keywords and report occurrence counts and a score.

## Source layout

- [`A1_T1_S12_20230519.cpp`](A1_T1_S12_20230519.cpp) — All four utilities and the interactive menu.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "A1_T1_S12_20230519.cpp" -o toolkit
./toolkit
```

## Scope and limitations

A learning exercise. Keyword scoring is a simple heuristic for awareness, not a reliable email security classifier; it has no trained model or validated phishing detection rate.
