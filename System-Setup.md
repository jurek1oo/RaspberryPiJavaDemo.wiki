# System Setup

## 1. Development PC

You can use Windows  or Linux PC for the development.

### 1.1 Windows PC

You need Java installed on your PC. I have used OpenJDK 13 on my laptop. The example code project jar has been compiled to comply with java 11. I have used OpenJDK to be compatible with Raspberry Pi Java. OpenJDK is more up to date with Pi CPU, I hear. 

Next, select IDE of your choice to write the code in Java. I went through a few of them before I have settled on IntelliJ Idea Community 2020.1. The selection was a compromise between response speed and the features. You can download it here: 
https://www.softpedia.com/get/Programming/Coding-languages-Compilers/IntelliJ-IDEA-Community-Edition.shtml

To talk to your Pi you need ssh client on Windows. Windows 10, now (April 2020) has ssh installed as part of the the system. You need to enable ssh client on your laptop. Instruction are here:
https://winaero.com/blog/enable-openssh-client-windows-10/

In this project, you will use ssh and scp clients (agents). You do not need to install ssh server. 
And that is it, you are ready to play with Pi.

### 1.2 Linux PC

As most Linux distributions have ssh / scp enabled and java installed, there is not much to do here. I have used Ubuntu 18.04 with OpenJDk 13 and IntelliJ Idea Community 2020.1.

Select and install IDE of your choice on the Linux. Check installed Java version:

##### $> java -version

## 2. Raspberry Pi 3

You need Java installed on your Pi. As I have mentioned in 1.1 I have installed OpenJDK 13 on Pi.

Check Java version of your system with:

##### java -version
