I will accumulate notes on building YodaQA in Eclipse (on a Windows box).

* Start by adding Gradle to Eclipse using a update site linked here:
[https://github.com/spring-projects/eclipse-integration-gradle/](https://github.com/spring-projects/eclipse-integration-gradle/)  : I chose _latest release_.

* Create a New java project, and set its root directory to the location where YodaQA is pulled by git.

* Right click on the project, navigate to Configure, and change to a Gradle project.  Building will take a while; the system creates a /build directory and downloads all the dependencies.

That is where the work is to date. I plan to edit this as I proceed.

Known to do:
* The file cz.brmlab.yodaqa.pipeline.YodaQA has a line of code (49) with a hard-coded reference to a specific Solr server: that line really needs, for example, to reference a Solr at localhost or some local server.  In the long run, it will be useful to create some sort of properties file for YodaQA where those hard-coded values can be configured.

* It remains to be discovered how to use gradlew,bat inside Eclipse for the various runtime chores.

20150126 Update<br/>
gradlew.bat build calls for the JDK javac code, whereas Eclipse uses its own internal compiler, which gradle knows nothing about. I am finding that one cannot tell Eclipse to use the JDK since it will then rely on the JRE found in the JDK install directory. It appears that gradlew.bat must be run from a console outside Eclipse.
