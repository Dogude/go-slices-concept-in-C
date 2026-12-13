# Go Slices Mechanics (C Implementation)  
This study aims to investigate slice semantics of the Go Programming Language.  
A slice is a header that knows its length and capacity as well as its data pointer.  
A Sub-slice also points to the main slice's memory location.  
if length of slice reaches to its full capacity, as demonstrated by code :  
      new memory will be allocated, old items will be copied to this location.  
      




