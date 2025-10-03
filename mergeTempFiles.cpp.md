At this point we should have 256 files of sorted packed integer and frequency pairs. The final step before constructing the index is to merge them into a single sorted sequence. Because each file is already sorted, this is a classic merge sort problem.

### Two-Level Merge
We will perform the merge in two rounds:
1) Group the 256 files into 16 groups of 16. Each group is merged independently in its own thread.
2) The 16 outputs are merged into 1 final file. 

### Heap-Based Merging
Each merge process operates as follows:
- A fixed number of elements are buffered from each input file.
- A priority queue (min-heap) is used to keep track of the current smallest element across all files.
- At each step, the smallest element is removed from the heap and written to the output file.
- The next element from the corresponding buffer is inserted into the heap.
- If an input stream is exhausted, it simply drops out of the heap.

This continues until all input files are read, leaving a single sorted output.

By parallelizing the first round, we reduce the total time taken to get each intermediary file. This heap method also guarantees that only a small number of elements are ever kept in memory. 
