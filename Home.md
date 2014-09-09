The file plugin provides a number of methods that help you deal with files and archives.

**LATEST VERSION: 0.1.0**


# Loading the Plugin

Here is how you load this plugin:

```groovy
file = loadPlugin(id: "org.savantbuild.plugin:file:0.1.0")
```


# FileSets

Most of the methods on the file plugin use FileSets to identify files. The fileSet and optionalFileSet methods allow you to specify files that are either required or optional. If a required FileSet references a **dir** that doesn't exist, an exception will be thrown.

You can also reduce a FileSet by supplying it with a list of patterns to include. These patterns are Regular Expressions (NOT Ant style expressions). These are specified via the **includePatterns** parameter.


# Copying Files

The **copy** method on the file plugin allows you to copy files between directories. Here is an example of using this method:

```
file.copy(to: "build/distributions/bin") {
  fleSet(dir: "src/main/scripts")
}
```

This copies all of the files (recursively) from the **src/main/scripts** directory to the **build/distributions/bin** directory.

Here's an example that only copies a specific set of files.

```
file.copy(to: "build/distributions/bin") {
  fleSet(dir: "src/main/scripts", includePatterns: [/.*\.sh/])
}
```

This copies all of the files (recursively) from the **src/main/scripts** directory with an extension of **.sh** to the **build/distributions/bin** directory.


# Jarring Files

The **jar** method on the file plugin allows you to create Jar files. Here is an example of using this method:

```
file.jar(file: "build/jars/foobar.jar") {
  fileSet(dir: "src/main/java")
  optionalFileSet(dir: "build/output")
}
```

This add all of the files in the **src/main/java** directory to the jar file **build/jars/foobar.jar**. It also optionally adds all of the files from the **build/output** directory to the jar file if that directory exists.


# Pruning

The **prune** method on the file plugin allows you to delete a directory and everything inside it. Here is an example of using this method:

```
file.prune(dir: "build/classes/main")
```

**NOTE**: This method correctly handles symlinks by removing the link. This DOES NOT traverse symlinks.


# Tarring Files

The **tar** method on the file plugin allows you to create Tarballs. The files in the tarball retain the mode of the original file, but not the owner and group. Here is an example of using this method:

```
file.tar(file: "build/tars/foobar.tar.gz", compress: true) {
  fileSet(dir: "src/main/java")
}
```

This adds all of the files in the **src/main/java** directory to the tarball **build/tars/foobar.tar.gz**. This also compresses the tarball.