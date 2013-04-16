### Importing files
Importing files in eve is done using the keyword `import`. Like Java or Python, eve will search for the file in two directories. The current working directory of the application (usually where the file is located), and the default library folder. Importing files, depends on how they are written and structured.
Before we speak further about imports, let's talk about packages.

### Packages

### Packages
Eea

Example:
```java
# File System.eve
package System;

proc print(String msg)
   printf("%s", msg.string);
end

proc println(String msg)
   printf("%s\n", msg.string);
end
```