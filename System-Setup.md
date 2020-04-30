# System Setup

## 1. Development PC

You can use Windows  or Linux PC for the development.

### 1.1 Windows PC

You need Java installed on your PC. I have used Java 13 on my laptop. Project jar has been compiled to comply with java 11. I have used OpenJDK to be compatible with Raspberry Pi Java. OpenJDK is more up to date with Pi CPU, I hear. 

Next, select IDE of your choice to write code in Java.I went through a few of them before I have settled on InteliJ Idea Community 2020.1. The selection was a compromise between response speed and features. You can download it here: 
https://www.softpedia.com/get/Programming/Coding-languages-Compilers/IntelliJ-IDEA-Community-Edition.shtml

To talk to your Pi you need ssh client on Windows. Windows 10, now (April 2020) has ssh installed as part of the the system. You need to enable it. Enable ssh client on your laptop. Instruction are here:
https://winaero.com/blog/enable-openssh-client-windows-10/

In this project, you will use ssh and scp clients. You do not need to install ssh server. And that is it, you are ready to play with Pi.

## 2. Raspberry Pi

You need Java installed on your Pi. 
Check Java version of your system with:

##### java -version
