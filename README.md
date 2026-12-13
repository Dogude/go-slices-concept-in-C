# Go Slices Mechanics (C Implementation)  
* Slice is a header that includes actual pointer to memory block, len and cap.  
len is current writeable index in that memory block.  
cap is total length of block.  

* Slice of Slice is a header which includes actual pointer to memory block, len and cap.  
On the other hand, Slice of Slice is just a view to main slice's memory.

* When len(slice) == cap(slice) for any slice(until `append` call) in Go:   
Go runtime will create new memory block with zero's filled  
old items will be copied to new block.  

* In C implementation, malloc + memset + memcpy used.  
`s = append(s, 12)` // If len(s) < cap(s), no allocation will happen, existing memory will be used  
append function simply returns a new header(data*,len,cap) to its caller.  


