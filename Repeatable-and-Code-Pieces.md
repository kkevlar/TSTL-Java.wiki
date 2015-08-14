Repeatables and Code Pieces work together in TSTL-Java to represent a line in the TSTL source file.

#Definitions
##Repeatable
A Repeatable is an abstract Java class which represents a section of a TSTL Action Line which can modify itself to make one or more representations of itself in Java.  Each Repeatable has a "list size" which determines how many different versions of itself can be made.  This is why the `abstract getAsJava(int i)` method takes an integer; it needs to know what representation of itself it should output. **Note:** valid integers to pass to the `getAsJava` method fall between zero to "list size" - 1.

##PoolEntry
The most common subclass of Repeatable. This represents a group of variables defined in the TSTL pool. If INT is defined in TSTL as `pool: Integer %INT% 2` then the PoolEntry's list size is 2.  The legal values to call `getAsJava(i)` is 0 and 1.  Because groups of pool variables are stored as ArrayLists in Java, the `getAsJava` method will `return var_INT.get(0/1)`.

##NumRange
NumRange is also a subclass of Repeatable. In TSTL, it is represented by %[0..5]%, were 0 and 5 can be replaced with any integers as long as the second is greater than the first. For NumRanges the "list size" is calculated by `(hi-low)+1`.  `getAsJava` will return `low+i`.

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
2. Initialization string: `%INT%` Rest: `%INT% + %[0..5]%
3. `%INT%` is paired with a PoolEntry representing the var_INT pool value
4. The rest of the string gets split by "%".
5. Java Code Pieces become: `[" "," + "," "]`
6. The other strings are: `["INT","[0..5]"]`
7. These "other strings" are paired with Repeatables
  * "INT" is paired with the same PoolEntry as above
  * "[0..5]" creates a new NumRange to represent it
8. All these details are loaded into an ActionEntry to eventually make Action classes in SUT

#RepIds and RepVals
