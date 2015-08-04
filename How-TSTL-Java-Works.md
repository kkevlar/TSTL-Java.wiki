**Note:** this page is about the inner workings of TSTL-Java. For a step-by-step tutorial on running tests with this tool, see ["Getting Started with TSTL-Java"](https://github.com/flipturnapps/TSTL-Java/wiki/Getting-Started-with-TSTL-Java).
#Behind the scenes of TSTL-Java

Learning how TSTL-Java works behind the scenes will allow you to modify or customize how the tool runs, or what it is doing in the background.

**A quick definition:** *TSTL-Java Home Directory* is not an environment variable, but, depending on the operating system, can be defined as:
* `C:\Users\<user_name>\AppData\Roaming\tstljava` on Windows machines
* `$HOME/.tstljava/` on non-Windows machines 

##Installation
Please note that install, uninstall, and command line execution scripts are not yet available for Windows machines.


Newer releases of this tool come with an install package, stored as a .zip archive.  This package includes the following [files](https://github.com/flipturnapps/TSTL-Java/tree/master/tools/install):
* **install:** This shell (and soon to be) batch script installs the tool on a client machine, placing important tstl files. Requires root/admin permissions.
* **tstljava.jar:** This is the main file behind the work that TSTL-Java does. On installation, it is stored in the *TSTL-Java Home Directory*. Its responsibilites include:
  * Searching for and parsing a valid [.tstl file](https://github.com/flipturnapps/TSTL-Java/tree/master/tstl-samples).
  * Copying SUT.java and its dependencies to the gensrc folder within the working directory
  * Storing unused command line arguments
* **tstljava:** This script is responsible for making tstljava available at the command line.  Provides user-defined command line arguments to tstljava.jar at execution.
  * On Windows machines, you can find it in `C:\Users\Windows\` (aka %SYSTEMROOT%)
  * On non-Windows machines, it lives in `/usr/bin`
* **uninstall:** Careful, executing this script will not only remove the tstljava script from your command line path, but will also delete the *TSTL-Java Home Directory*.  Requires root/admin permissions.

##Running TSTL-Java from the command line
Once the tool has been installed, TSTL-Java can be executed from the command line by using `tstljava <switches>`.

###Dependency on the command line Working Directory
Because the project to be tested can live virtually anywhere on the disk, tstljava requires you to set your terminal/command prompt's working directory to where the software under test, .tstl source file, and generated files should go.  This can be set with the command `cd <path>`.

###Arguments at runtime (switches)
TSTL-Java supports a variety of arguments (aka switches) supplies through the command line. Here they are listed in order from simple to complex. 
* **-h,--help:** Displays help.*
* **-x,--noparse:** Forces tstljava to go directly into a tester without parsing a tstl source file first. Useful if the tstl file is unchanged since the last time you ran without this switch.  If the generated source/binaries have been deleted are haven't been generated yet, tstljava will have errors. *
* **-t,--tstl:** Path to tstl file (if not in working directory).
  * Must be a valid filepath which can be used to construct a java.io.File.
* **-j,--classpath:** Path to Jars or directories to add to the classpath at compiletime and runtime. Should be used when outside dependencies are required, or the code under test will be stored in an unexpected location.
  * Each path can be absolute or relative to the working directory.
  * Paths should be separated by **~** **:** or **,**
* **-r,--allowreinit:** Should tstljava overwrite unused pool variables to generate tests? "0" means never, "1" allows re-initialization when it is explicitly defined in tstl with a "~", and "2" forces the tester to treat all variables (used or unused) as used- making them candidates for being overwritten. Default is (1). 
* **-m,--timeout:** Timeout in milliseconds. Default is one minute (or 60000 ms).
* **-d,--printdelay** Delay (in millisecons) between entire tests printed. Default is 10 seconds (or 10000 ms).
* **-i,--ignorecheck:** Should the tester ignore `property:` lines in tstl? Key: **0**=never, **1**=when not reducing tests, **2**=always.
  * The defualt state of this switch is "never" **(0)**.
* **-c,--tests:** Number of actions per test.  After each "test", the pool is reset. Defualt number is 1000 actions.
* **-a,--noappend:** If provided, the final (failing) action will not be appended to the end of each test subtest when reducing. If in doubt, do not include this switch.*
* **-p,--path:** Path to working directory. If using the command line utility (ie `tstljava <switches>`), then this will be provided automatically.  If you are running TSTL-Java directly from its .jar archive, it must be manually provided for the tool to function properly.

All items marked with an (*) do not require an argument to be passed with the switch.

###Parsing, and the generated SUT.java
When once executed, tstljava.jar will search the working directory for a .tstl [source file](https://github.com/flipturnapps/TSTL-Java/tree/master/tstl-samples). Once found, classes and folders will be generated and stored in the working directory. 
####SUT.java
The generated java source file made from the .tstl source file. Contains the entire test defined by the .tstl file.  Tester classes use this class to run tests.

####gensrc folder
Contains SUT.java and its dependencies (as .java source files) 

####genbin folder
Compiled Java binaries from the gensrc folder.

####lib folder
TSTL-Java dependencies. Client source code dependencies and libraries can live here too.

###User-defined classes and binaries
If at all possible, client java source files should be put in *TSTL-Java Home Directory*/src/. If your source is packaged up, (ie com.company.example.project), TSTL-Java will recurse through subdirectories of src. Otherwise, add the .jar archive or source directory to the classpath with -j switch.

####Code coverage
See ["The .tstl Source File"](../wiki/The-.tstl-Source-File) to learn how to get source code coverage on client classes.