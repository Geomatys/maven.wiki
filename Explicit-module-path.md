This page describes the first work item for better support of Java Module Platform System (JPMS) with Maven.
In Maven 3, an artifacts of type `jar` could be placed on the class-path or on the module-path,
depending on an heuristic rule on which users have no control.
It was a problem because the behavior of a library can be sensitive to the kind of path where it is placed.
In particular, all methods based on reflection behave differently:
service loaders do not load services in the same way, which can potentially causes failure to load services
(problem demonstrated by a [test case](https://github.com/Geomatys/MavenModulepathBug));
classes loading after application startup, e.g., for adding plugins, are done in a completely different way
(using `ClassLoader` versus `ModuleLayer`), _etc._
For resolving those problems, developers need more control about which path to place dependency on.
To achieve this goal, the following types are proposed for Maven 4:
`jar`, `test-jar`, `classpath-jar`, `modular-jar` and more
(the two first types already exist in Maven 3).

# Description of artifact types
Each sub-section below describes one artifact type.

## jar
JAR file that can be placed either on the class-path or on the module-path.
The path (classes or modules) is chosen by Maven or by the plugin, possibly using heuristic rules.
In Maven 3, the heuristic rule is to use the module-path if and only if:

* the dependency is modular,
* and the project using the dependency is modular.

Whether to use the same conditions unchanged in Maven 4 or not has not yet been decided.
We may drop the last condition, which was the cause of problems demonstrated by above-cited test case.
Or we can make the code more complex by checking whether applying the second condition would break the dependency.

For deciding if a dependency is modular (i.e., for responding to the first condition),
the algorithm examines the path to the dependency as below
(note: _package hierarchy_, _module hierarchy_, and _module source hierarchy_ are terms defined in
[Oracle's documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html#directory-hierarchies)):

* If the path is an output directory, then there is a choice:
  * **Package hierarchy:** If a `module-info.class` file is found at the root, the dependency is modular.
  * **Module hierarchy:** Otherwise, if `module-info.class` files are found in sub-directories at a deep
    intentionally restricted to one level, then the dependency is modular.
  * There is no check for Module Source Hierarchy because the dependencies are assumed to be compiled code, not source.
* Otherwise, if the given path is a JAR file, then there is a choice:
  * If a `module-info.class` file is found in the root directory or in a `META-INF/versions/{n}` subdirectory,
    the dependency is modular.
  * Otherwise, if an `Automatic-Module-Name` attribute is declared in the `META-INF/MANIFEST.MF` file,
    the dependency is modular.
* Otherwise, the dependency is considered non-modular.

## classpath-jar
JAR file to unconditionally place on the class-path.
If the JAR is modular, then its module information is ignored.
This type is new in Maven 4.

## modular-jar
JAR file to unconditionally place on the module-path.
If the JAR is not modular, then it is loaded by Java as an unnamed module.
This type is new in Maven 4.

## test-jar
JAR file containing test classes. If the main artifact is placed on the class-path
(`jar` or `classpath-jar` types), then the test artifact will also be placed on the class-path.
Otherwise, if the main artifact is placed on the module-path (`jar` or `modular-jar` types),
then the test artifact will be added using `--patch-module` option.

The rule are a more complex for the output test directory.
In that case, the algorithm is as below.
Those rules may seem arbitrary, but actually most of them are mandated by the compiler.
For example, it is not legal to place two modules of the same name in the module-path:
one of them must be patching the other.

* If *module hierarchy* is detected in either the main output or the test output, then:
  * For each module found in both outputs, place the path to the test classes
    of that specific module in a `--patch-module <module>=<path>` option.
  * For each module that exists in the test output but not in the main output,
    place the path to the test classes of that specific module on the module-path.
* Otherwise, if the main output is modular, unconditionally place the path
  to the test classes in a single `--patch-module <module>=<path>` option.
* Otherwise (no module), place the path to the test classes on the class-path.

## doclet
JAR file to place on Javadoc `-docletpath` option.
Not yet implemented in current prototype.

## taglet
JAR file to place on Javadoc `-tagletpath` option.
Not yet implemented in current prototype.

## processor
JAR file to place on Javac `--processor-path` option.
Not yet implemented in current prototype.


# Changes in Maven API
To support above types, new classes and methods are added.
An idea to keep in mind is that the class-path, module-path and patch-modules option
need to be computed together, so having separated methods for computing them separately is not practical.

* `PathType`: an enumeration-like class for identifying where a dependency can be placed:
  class-path, module-path, doclet-path, _etc._ A dependency may declare more than one type of path.
  For example, a library may declare that the JAR file can work on both the class-path and the module-path.
* New `getDispatchedPath()` method in `DependencyResolverResult` returning a map of paths for each path type.
* New method in `DependencyResolverRequest` for specifying the types of path of interest.
  For example, the compiler plugin may declare that it is interested in the class-path and module-path,
  but not in doclet and taglet paths. This information can resolve ambiguities when a dependency declares
  that it can be placed on many types of path.

# Pull request
* JIRA task: https://issues.apache.org/jira/browse/MNG-8015
* GitHub PR: https://github.com/apache/maven/pull/1378
