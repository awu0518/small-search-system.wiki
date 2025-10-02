The collection is about 3gb on disk, so processing the entire collection in main memory is not feasible. Therefore, to read the collection we generate 256 temporary files to later do an I/O efficient merge sort. Since the collection has about 8.8 million documents, each file will contain the terms of about 34k documents.

We also maintain 3 other data structures:
Lexicon: this is a dictionary that maps a word to an uint32_t, this is a temporary lexicon just to make sorting more efficient.
TermToWord: this is a vector that is basically the opposite of the lexicon. Given a termID, you can index this vector to get the word back. This will be necessary to build the actual lexicon for the index.
Page Table: this is a dictionary that maps a document ID to the number of words in that document, this is necessary for computing BT25 in query processing.

Another thing to discuss before parsing the collection is how we store the collection. Since the termID and docID both fit within 32 bits, we pack them together into a 64 bit number as shown:

[ — 32 bit termID — — 32 bit docID — ]

This makes sorting these temporary files very easy, combinations are sorted first by the termID and then by docID rather than comparing strings and then docIDs. These can then be unpacked via some bit manipulation for the actual index. 

For each document, we first retrieve them from the .tsv file using simple C++ input as the input is well defined. Then we tokenize the document into a vector of words. During this tokenization, we normalize the words by removing capitalization and attempting to remove nonalphanumeric characters with regex. 

With the tokens, we check if a token already has a termID within the lexicon. If not, we add it to the lexicon and append the word to TermToWord. We then pack these two unsigned integers and store them within a buffer. We can also easily add an entry to the page table by storing the length of the vector. 

After the buffer contains all the terms in 34k documents, we can then sort the buffer and slightly condense it. Consider the example buffer of 0, 0, 0, 1, 2. We loop through the buffer and check if the current term is the same as the previous one, incrementing a frequency count. If not, we then write to disk the packed number and the frequency of that packed number. That previous example would become 0 3 1 1 2 1 on disk. Then we clear the buffer and continue, after all documents are parsed we can then write the other 3 structures to disk for other programs to access. 
