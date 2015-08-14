Repeatables and Code Pieces work together in TSTL-Java to represent a line in the TSTL source file.

#Parsing

Consider an initialization action line of tstl: `%INT% := %INT% + %[0..5]%`

The action line parse method (found in TstlConstants) takes the following actions:
* Splits the line based on the initialization (`:=`) identifier.
* The pool variable being initialized is paired with a PoolEntry.
* The rest of the line is padded with spaces, then split by variable identifiers (`%`).
* The odd indexes of the split result become Java Code Pieces for the ActionEntry. 
* The even indexes of the split result get paired with Repeatables.

Here is a demonstration of the above steps.

1. Original line: `%INT% := %INT% + %[0..5]%`
2. Next line 
3. following line