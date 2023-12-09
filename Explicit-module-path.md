This page describes the first work item for better support of Java Module Platform System (JPMS) with Maven.
In Maven 3, an artifacts of type "jar" could be placed on the class-path or on the module-path,
depending on an heuristic rule on which users have no control.
In Maven 4, the following types are available:

* `jar`: artifact type name for a JAR file that can be placed either on the class-path or on the module-path.
  The path (classes or modules) is chosen by the plugin, possibly using heuristic rules.
  This is the behavior of Maven 3.
* `classpath-jar`: artifact type name for a JAR file to unconditionally place on the class-path.
  If the JAR is modular, its module information are ignored. This type is new in Maven 4.
* `modular-jar`: artifact type name for a JAR file to unconditionally place on the module-path.
  If the JAR is not modular, it is loaded by Java as an unnamed module. This type is new in Maven 4.
* `test-jar`: artifact type name for a JAR file containing test classes. If the main artifact is placed on the class-path
  ("jar" or "classpath-jar" types), then the test artifact will also be placed on the class-path.
  Otherwise, if the main artifact is placed on the module-path ("jar" or "modular-jar" types),
  then the test artifact will be added using `--patch-module` option.
