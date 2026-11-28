#### Main advantages of keeping 1D vectors
- ##### Cache
	Modern processors read data from the RAM in batches, called **cache lines**, here having a 1D array implies that data are contiguous in the memory. 
	Having a 2D array, which is a pointer of pointers, implies that the processor have to do some memory jumps, which end in cache misses.
- ##### Simplicity and compute performance
	In order to access an index we simply have add/multiply instructions (we have to compute the index), instead of having jump instruction, which are slower.
- ##### Memory management
	Vectors are a unified block of memory, which have several benefits:
	- Easy to *allocate*.
	- Easy to *clear*.
	- Often, it has *ultra-optimized functions* from the standard library.
