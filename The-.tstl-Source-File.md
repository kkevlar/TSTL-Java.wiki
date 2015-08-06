#Syntax
TSTL stands for Template-Based Scripting Language, and as such, tstl is its own scripting language and has some special Syntax.  Even TSTL-Java has its own flavor of syntax.
##Types of Lines
###Pool Line
A major feature of tstl is a pool of variables which can be acted upon by various actions. To define one of these variables, use the line `pool: Class %VARNAME% #` where "Class" refers to the class name of the object to be created (all pool variables must be objects, not primatives), "VARNAME" refers to the name of the variable stored in the pool, and "#" refers to the number of such type of variable which the pool contains. 

To use this variable in an action, replace what variable name would be valid in Java code with `%VARNAME%`, where "VARNAME" refers to the definition in the pool lines. When there are multiple variables from the same `pool:` entry, `%VARNAME%` refers to all of them at once; an action will be created for each relevant value in the pool.

###Action Line
An action line defines an action on your code that tstl can make. All actions will be made into a generated Java class, all implementing the [Action](https://github.com/flipturnapps/TSTL-Java/blob/master/src/Action.java) interface. Actions normally act on pool values (see above), whether initializing them or calling methods on them.

####Initialization Actions
Actions that initialize pool values use the `:=` identifier.  An example Initialization Action could be: `%INT% := %[0..5]%`.  **Note:** if the pool contains three INTs (ie `pool: Integer %INT% 3`) then this action will have 3 x 6 = 18 different action classes.  This is because each of the three ints can be initialized with one of six (0,1,2,3,4,5) values.  

If the pool value attempting to be initialized is a non-null value and a method hasn't been used in another action, this action will be disabled and not be called by a tester until one of the aforementioned conditions become false. **Exception:** If the variable being initialized is preceded by a "~", the initialization action will be enabled regardless of the above conditions: `~%INT% := %[0..5]%`

####Non-Initialization
Actions which do not contain the `:=` identifier will not initialize a pool value, but often will use the pool values. These types of actions will still be converted to classes implementing Actions, and are treated the same as initializations.
 
##Tags

###'@import' tag
A line starting with `@import` will import the package or class supplied after the tag. The line `@import java.awt.Color` will import the Color class.
###'source:' tag
Use this tag to mark java files for code coverage with the [emma tool](http://emma.sourceforge.net/). This tag should be used nearly the same as the import tag. `source: com.company.example.*` will get code coverage on source code on the files in  the ***working_dir*/src/com/company/example** folder. If a jar file is being tested, the package within that jar, "com.company.example" will be evaluated for code coverage.
###'property:' tag
After each action, each condition stated after these tags must evaluate true, otherwise the last action is considered a failure, as if it crashed. Properties must evaluate for all instances of each pool entry. If the pool is defined as `pool: Integer %INT% 3`, then the property `property: %INT% == null || %INT% > -1` will test all of the %INT%'s in the pool- %INT,1% %INT,2% and %INT,3% must be either null or non-negative; otherwise, the last action will be considered a failure and be reported to the user.
##Explicit Guards
Properties should roughly evaluate to a Java conditional statement. Pool variables referenced in a property entry have a special syntax: `%VARNAME,#%`, where VARNAME is the name of the pool variable, and the "#" refers to a certain occurrence of the variable within the following action.  An explicit guard could look like `%INT,1% > -1 ->`, where the first occurrence of %INT% will be tested.  If the action continues with `%ARRAYL% := %FACTORY%.createEmptyArrayList(%INT%)`. In this case, this (fictional) method will never try creating a list with a negative size. 