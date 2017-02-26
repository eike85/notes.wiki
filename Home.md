# Code Coverage with Jacoco

## Using Output file

Put the following jvm parameters to Server that you want to run.

> -javaagent:/Users/path-to-agent/jacocoagent.jar=destfile=/path-to-save/jacoco.exec,append=true,includes=com.my.*

When the server starts, the empty jacoco.exec is created. Initially the file size is zero. Once the server shuts down the data file (jacoco.exec)is written. Detail parameters can be found in [jacoco](http://www.eclemma.org/jacoco/trunk/doc/agent.html)

If the server is not properly shut down, the data file will not be written, remains the size zero.

## Using Output tcpserver


How to Generate Reports from Eclipse

Install [jacoco](http://www.eclemma.org) plugin to eclipse. 
Import executed data file.
Open Coverage View.
Right Click "Export Session" -> "Coverage Report"


![image](https://cloud.githubusercontent.com/assets/11224406/23338797/1dece464-fc4f-11e6-9c88-42b03b966616.png)


