QVM is the first and main target of the qbee compiler. It's a stack machine with multiple separate sections of memory separate from each other. Each section contains a number of memory cells. Memory cells are typed and can contain any primitive QB type, or a reference to another cells (in the same section or another section).

# Memory Cells

## Primitive Types
The primitive types that each cell can hold are:
 - INTEGER: 16 bit integer
 - LONG: 32 bit integer
 - SINGLE: 32 bit float
 - DOUBLE: 64 bit float
 - STRING: A variable length string. Current string length is stored inside the cell.
 - FIXED_STRING: A fixed-length string. Max length of the string is stored inside the cell.
 - REFERENCE: A reference to another cell in the same section or another section.

### References
A reference contains the following fields:
 - Section ID: The ID of the memory section the reference points to
 - Index: An index to a cell in the specified memory section.

## User-defined Types (Structs)
Values of user-defined types are simply contiguous ranges of cells, each potentially holding a value of a different types. If a user-defined type contains other user-defined types, these are simply expanded inside of it. For example, consider the following type:

```
TYPE Point
   x AS INTEGER
   y as INTEGER
End TYPE

TYPE Rect
   topleft AS Point
   bottomright as Point
END TYPE
```

A value of type Rect, simply contains four cells of type INTEGER. For reading a the `bottomright.x` field of such a value, we simply read the third cell in the region of memory where the value is laid out.

## Arrays
Arrays are also contiguous ranges of memory, similar to user-defined types. The cells belonging to an array, however, all have the same type.

There are two types of arrays:

 - $STATIC arrays are simply contiguous ranges of similarly-typed cells. They also have a header at the beginning denoting dimensions of the array.
 - $DYNAMIC arrays are references to $STATIC arrays.

The header of an array contains the following cells (all have a type of INTEGER):
 - Cell 0: Reserved. Always a value of zero.
 - Cell 1: The number of the dimensions of an array.
 - Cell 2: The lower bound of the first dimension of the array
 - Cell 3: The upper bound of the first dimension of the array
 - Cell 4: The lower bound of the second dimension of the array.
 - Cell 5: The upper bound of the second dimension of the array
 - ...
So the header size depends on the dimensions of the array. A one-dimensional array has a head of four cells, for example.

# Memory Sections

The VM contains the following memory sections:
 - Code (section id=0): This is not an actual memory section, since it can't be referenced by any other reference. Attempting to read from this section or write to it would result in a fatal error.
 - Const (section id=1): Contains string literals. Can only be read from.
 - Globals (section id=2): Contains global variables.
 - Stack (section id=3): The machine stack used by most instructions to read operands from and write results to.
 - Heap (section id=4): This section contains dynamically allocated arrays.
 - Frames (section id=100..): Each SUB/FUNCTION call has a frame section created for it where arguments and local variables reside. The frame is destroyed when the routine returns and all dynamic arrays pointed to in it (by references) are freed.