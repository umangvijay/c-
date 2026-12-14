# C++ page replacement experiments

Compare how three algorithms choose which page to evict when memory is full. Each standalone program prints a trace so you can see where hits and faults occur.

| Program | Eviction rule |
| --- | --- |
| [fifo.cpp](fifo.cpp) | Remove the oldest arrival. |
| [lru.cpp](lru.cpp) | Remove the page whose last use was furthest in the past. |
| [optimal.cpp](optimal.cpp) | Look ahead in the reference sequence and replace the page needed furthest in the future. |

## Run a comparison

Build from source with a C++17 compiler. Use a separate output directory to keep the existing files intact.

```bash
mkdir -p build
for policy in fifo lru optimal; do
  c++ -std=c++17 "$policy.cpp" -o "build/$policy"
  printf '8\n1 2 3 1 4 2 5 1\n3\n' | "./build/$policy"
done
```

The example supplies eight references followed by three memory frames. Repeat with a different positive frame count and compare the final hit and fault totals. Optimal replacement uses future information, so it serves as a comparison for the online policies.

The other C++ files are independent programming exercises. Compile one entry point at a time.
