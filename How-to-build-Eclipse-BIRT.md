### Prerequisites
* git should be installed
* your ssh public key should be set in your github account

### Step 1 - Install a suitable Java Development Kit (JDK) version 1.8
* A JDK for java version 1.8 can be downloaded here: https://adoptopenjdk.net/
* download and unpack the JDK
* set the environment variable JAVA_HOME to the directory of the unpacked JDK

### Step 2 - Install maven
* You can download Apache Maven version 3.5+ here: https://maven.apache.org/download.cgi
* download and unpack the Maven binaries
* extend the PATH environment variable to include the path to the 'bin' directory of the Maven installation
* running 'mvn --version' on the command line should output the installed Maven and Java versions

### Step 3 - Download the BIRT source code
* clone the github repository:

    cd ~/git  
    git clone git@github.com:Flugtiger/birt.git