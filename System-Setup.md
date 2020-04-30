# System Setup

## 1. Development PC

You can use Windows  or Linux PC for the development.

### 1.1 Windows PC

You need Java installed on your PC. I have used Java 13 on my laptop. Project jar has been compiled to comply with java 11. I have used OpenJDK to be compatible with Raspberry Pi Java. OpenJDK is more up to date with Pi CPU, I hear. 

Next, select IDE of your choice to write code in Java.I went through a few of them before I have settled on InteliJ Idea Community 2020.1. It is free and it was a compromise between response speed and features. You can download it here: 
https://www.softpedia.com/get/Programming/Coding-languages-Compilers/IntelliJ-IDEA-Community-Edition.shtml

To talk to your Pi you need ssh client on Windows. Windows 10 now (April 2020) has ssh on the system. You just need to enable it. You just need ssh client on the laptop. Instruction are here:
https://winaero.com/blog/enable-openssh-client-windows-10/

In this project, you will use ssh and scp clients. You do not need to install ssh server, for your laptop to receive ssh calls. And that is it, you are ready to play with Pi.

## 2. Raspberry Pi

You need Java installed on your system. Project jar has been compiled with java 11. You can change Java version in pom file, and recompile the project with maven (mvn). This project works with Java 8 as well, as it is my Raspberry pi 3 Java version. 
Check Java version of your system with:

##### java -version

To recompile and build snapshot jar without running tests, copy the project source, change to project directory and:

##### mvn package -Dmaven.test.skip  

Install maven, if needed.

Getting help, change to place where you downloaded jar, and run in terminal window:

##### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -help

Replace ? with jar version.