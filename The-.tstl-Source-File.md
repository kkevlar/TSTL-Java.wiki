##Syntax
TSTL stands for Template-Based Scripting Language, and as such, tstl is its own scripting language and has some special Syntax.  Even TSTL-Java has its own flavor of syntax.
###'@import' tag
A line starting with `@import` will import the package or class supplied after the tag. The line `@import java.awt.Color` will import the Color class.
###'source:' tag
Use this tag to mark java files for code coverage with the [emma tool](http://emma.sourceforge.net/). This tag should be used nearly the same as the import tag. `source: com.company.example.*` will get code coverage on source code on the files in  the ***working_dir*/src/com/company/example** folder. If a jar file is being tested, the package within that jar, "com.company.example" will be evaluated for code coverage.
###Explicit Guards
Properties should roughly evaluate to a Java conditional statement. Pool variables referenced in a property entry have a special syntax: `%VARNAME,#%`, where VARNAME is the name of the pool variable, and the "#" refers to a certain occurrence of the variable within the following action.  An explicit guard could look like `%INT,1% > -1 ->`, where the first occurrence of %INT% will be tested.  If the action continues with `%ARRAYL% := %FACTORY%.createEmptyArrayList(%INT%)`. In this case, this (fictional) method will never try creating a list with a negative size. 