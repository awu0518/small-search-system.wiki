### Partitioning into Manageable Files
The collection is about 3gb on disk, so processing the entire collection in main memory is not feasible. Therefore, to read the collection we generate 256 temporary files, each file containing the terms of about 34k documents. This strategy allows us to keep a bound on memory usage and lets us use in-memory sorting within each partition.

### Supporting Structures
We also maintain 3 other data structures that will be useful in indexing and querying:
- Lexicon: this is a dictionary that maps a word to a numeric identifier (termID, 32 bits). This is a temporary lexicon that ensures subsequent processing can work with integers rather than strings, and won’t be used past this stage.
- TermToWord: this is a vector that is the inverse mapping from termID to a string. This will be necessary to build the actual lexicon for the index.
- Page Table: this is a dictionary that maps a document ID (docID) to the number of words in that document, this is necessary for computing BT25 in query processing.

### Compacting IDs
To reduce sorting complexity, each occurrence of a term is encoded as a 64-bit key:

[ — 32 bit termID — | — 32 bit docID — ]

This packing scheme ensures that comparisons first prioritize the termID, then the docID without requiring string operations or multiple sorts. These can then be unpacked via some bit manipulation for the actual index. 

### Document Parsing and Tokenization
For each document, we proceed as follows:
1) Read and Tokenize: the .tsv is read using simple C++ input as input is well defined and split into tokens. Tokens are normalized by lowercasing and removing nonalphanumeric characters.
2) Assign IDs: if a token does not have a termID yet, it is added to the lexicon and TermToWord
3) Pack and Buffer: the termID and docID pair are packed into a 64-bit integer and appended to a buffer. The document’s word count is also stored into the page table.

### Condensing and Writing
After the buffer contains all the terms in 34k documents, we can then sort the buffer in memory. We can also condense duplicates of packed integers into (packed int, frequency) tuples. 

Consider the example buffer of [0, 0, 0, 0, 1, 2, 2, 2]. This is written to disk as [0 4 1 1 2 3] by iteratively keeping count of repeating numbers and writing a pair to disk whenever a different number is encountered. This reduces disk usage and accelerates later merging. 

After all of the documents are processed, termToWord and the page table are also written to disk so that later components can reuse these structures.
