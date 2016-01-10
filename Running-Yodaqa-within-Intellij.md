I report what I have tried to get the yodaqa system to work within Intellij here. Before launching Intellij, I follow the steps to install yodaqa in a terminal:

    ./gradlew check
    echo | ./gradlew run -q

Then open the build.gradle file with Intellij. Intellij would report loads of errors and it is not possible to run yodaqa at this point.
Note: With IntelliJ IDEA 15 the next step might not be necessary. You should be able to directly go to the last step about editing the run configuration. At least for me it built and ran just fine.

To get rid of the errors, I do the following:

Select File>Project Structure from the top menu
In the window popped up, select Modules from the Project Settings menu
In the directory tree shown under the sources tab, look for <INSTALL DIRECTORY>/build/generated-src/main and select it. 
Deselect excluded under mark as.

To run yodaqa, I do the following:

Select Run>Edit Configurations
In the window popped up, Input web under Tasks and input -q under Script Parameters

Now running the configuration would work like ./gradlew web -q






