# Travelling Salesperson Problem

An interactive C++ comparison of exact search and route heuristics. It loads a weighted graph and lets you choose how to construct a tour.

## Key Features

- **Exact backtracking** explores candidate tours and prunes paths whose current distance already exceeds the best known tour.
- **Minimum-spanning-tree heuristic** builds a tree with Prim’s algorithm and visits its vertices in depth-first order to construct a tour.
- **Nearest-neighbour routing** builds a tour greedily. For supported geographic data, the implementation can estimate missing distances from latitude and longitude. [Algorithms](src/Menu.cpp)

## Build and run

Use CMake 3.26 or newer and a C++17 compiler.

```bash
cmake -S . -B build -DCMAKE_DISABLE_FIND_PACKAGE_Doxygen=TRUE
cmake --build build
cd build
./proj2_2324
```

The executable starts at the dataset menu. The CSV datasets are excluded from this repository. To compute a tour, put the original course data under `data/` at the repository root. The loader expects `data/Toy-Graphs/`, `data/Extra_Fully_Connected_Graphs/`, or `data/Real-world Graphs/` depending on the option selected. The [loader](src/GraphLoader.cpp) shows the CSV formats. Generated [API documentation](html/index.html) is included.

To try a tiny graph without the course dataset, save this CSV as `data/Toy-Graphs/stadiums.csv` in a fresh clone:

```csv
origin,destination,distance
0,1,3
1,2,4
2,0,5
```

Select **Toy Graph**, **Stadiums**, then **TSP using a backtracking approach**. Enter `y` at the confirmation prompt. The tour has distance **12**.
