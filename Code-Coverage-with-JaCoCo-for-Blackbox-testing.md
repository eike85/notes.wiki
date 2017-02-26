# Code Coverage with Jacoco for Blackbox testing

As a developer, I want to ensure that my code lines are executed during blackbox or integration or functional testing. It is mostly useful for a case that there is no time to prepare all the test cases in advanced. 

## Using Output file

Put the following jvm parameters to Server that you want to run.

> -javaagent:/Users/path-to-agent/jacocoagent.jar=destfile=/path-to-save/jacoco.exec,append=true,includes=com.my.*

When the server starts, the empty jacoco.exec is created. Initially the file size is zero. Once the server shuts down the data file (jacoco.exec)is written. Detail parameters can be found in [jacoco](http://www.eclemma.org/jacoco/trunk/doc/agent.html)

If the server is not properly shut down, the data file will not be written, remains the size zero.

## Using Output tcpserver
TODO

How to Generate Reports from Eclipse

1. Install [jacoco](http://www.eclemma.org) plugin to eclipse. 
2. Import executed data file.
3. Open Coverage View.
4. Right Click "Export Session" -> "Coverage Report"


![image](https://cloud.githubusercontent.com/assets/11224406/23338797/1dece464-fc4f-11e6-9c88-42b03b966616.png)


