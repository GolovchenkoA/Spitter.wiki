### Information
'Spitter' is project from book 'Spring in Action' (3th edition)

Project was developed on gradle 1.7

### Issue
If use different gradle version when import project in IDE (or just test\build) we get error.


For example: 

`gradle build`

FAILURE: Build failed with an exception.

* Where:
Build file 'C:\java-projects\sia3-code\Spitter\build.gradle' line: 6

* What went wrong:
A problem occurred evaluating root project 'spitter'.
> Could not set unknown property 'abbreviation' for root project 'spitter' of ty
pe org.gradle.api.Project.

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug
option to get more log output.

BUILD FAILED


### To fix the error we need:

1. Create new project with file build.gradle
build.gradle File contents:

task wrapper(type: Wrapper) {
	gradleVersion = '1.7'
}

2. In new project folder execute command
`gradle wrapper`

The following files will be created in the project folder:

_gradlew_

_gradlew.bat_


and folders: 

_gradle_

_.gradle_

3. This files and folders copy to the 'Spitter' project folder
4. Now we can use gradle wrapper to import the project
For Intellij IDEA we need to 'Use default gradle wrapper (recommended)'

If use commandline we can usage  gradlew.bat (for Windows) or gradlew (for Linux) 
Example
gradlew.bat build


