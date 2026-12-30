# Travelling Salesperson Problem

A C++ console application for exploring the trade-off between exact search and routing heuristics on weighted graphs. Developed for the Design of Algorithms (DA) course, 2023–2024.

## Key features

- **Exact backtracking:** searches tours starting at vertex 0, pruning paths whose accumulated distance exceeds the current best result.
- **Minimum-spanning-tree heuristic:** constructs a spanning tree with Prim’s algorithm and evaluates a depth-first traversal.
- **Nearest-neighbour heuristics:** greedily select nearby vertices; the geographic variant accepts a starting vertex and uses the graph's connectivity information. Where supported, missing distances can be estimated using the Haversine formula.
- **Comparison:** reports route distance and elapsed algorithm time through a common menu.

## Build and run

Requires a C++17 compiler and CMake 3.26 or newer. Doxygen is disabled below because the optional documentation build references a generated file that is not included.

```bash
cmake -S . -B build -DCMAKE_DISABLE_FIND_PACKAGE_Doxygen=TRUE
cmake --build build
cd build
./proj2_2324
```

Launch from the build directory. The original course CSVs are not included; the loader expects one of the following layouts under `data/` at the repository root:

- `Toy-Graphs/`: small edge-list CSVs such as `stadiums.csv`.
- `Extra_Fully_Connected_Graphs/`: headerless `edges_<size>.csv` files.
- `Real-world Graphs/graph1/` (or `graph2/`, `graph3/`): `nodes.csv` with coordinates and `edges.csv` with weights.

See the [CSV loader](src/GraphLoader.cpp) for the formats.

To try the exact solver without downloading a dataset, create `data/Toy-Graphs/stadiums.csv` in a fresh clone:

```csv
origin,destination,distance
0,1,3
1,2,4
2,0,5
```

Select **Toy Graph → Stadiums → TSP using a backtracking approach**, then enter `y` at the confirmation prompt. The expected tour distance is **12**.

## Implementation

- [Graph loading](src/GraphLoader.cpp) and [graph structures](src/data_structures/Graph.h)
- [Search algorithms and timing](src/Menu.cpp)
- [Generated Doxygen documentation](html/index.html)

This is an academic algorithm exercise. Exact search grows factorially and expects a valid return edge; the heuristics are not guaranteed to return optimal or valid Hamiltonian tours on arbitrary sparse graphs. The MST traversal may revisit vertices. No automated tests are included, and the instructions above have not been rerun during this documentation review.
