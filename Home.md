This wiki describes contributions to Maven 4 for better support of Java Platform Module System (JPMS).
The work is divided in the following parts, detailled in separated pages.
Each part can be done independently of the others.

* [Explicit module path](Explicit-module-path)
* [Default directory of modular project](Default-Module-Path)
* [Easier support of `--add-exports` and other parameters](https://github.com/Geomatys/maven-compiler-plugin/wiki/Module-info-patch)
* Filter Maven dependencies according module-info
* [Module Source Hierarchy](https://github.com/Geomatys/maven-compiler-plugin/wiki/User-guide#modular-project)
* Maven 4 support in NetBeans


# Java 17 requirement
This work requires Java 17 and later, because it needs to use `java.lang.module.ModuleDescriptor` class
which was introduced in Java 9. Other Java 17 features are opportunistically used.

# References

* [Maven & Gradle module path bug](https://github.com/Geomatys/MavenModulepathBug)
* [Issue on Maven JIRA](https://issues.apache.org/jira/browse/MNG-7855)
* [Initial experiment](https://cwiki.apache.org/confluence/display/MAVEN/Experiment+-+Explicit+JPMS+support)
* [Draft paper on Apache SIS modularization](https://geomatys.github.io/draft/Modularization.html)
