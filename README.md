# Go Slices Mechanics (C Implementation)  
This study aims to investigate slice semantics of the Go Programming Language.  
A slice is a header that knows its length and capacity as well as its data pointer. Furthermore, users can create a slices of any data type and they don't need to track their memory. Moreover, they can create a subslice of another slice. Consequently, subslice is just points to main slice's memory.
Ultimately, if length of slice reaches to its full capacity, as demonstrated by code, new memory will be allocated, old items will be copied to this location and old memory area will be garbage collected by mark and sweep algorithm. 
      




