# Software Development

## 1. Create Project in Your IDE

Clone the github's https://github.com/jurek1oo/RaspberryPiJavaDemo repo into the project directory.

Refresh the project pom.xml and reload the dependencies. 

Copy the build.properties.example to build.properties. Open build.properties and change the key values to your system parameters:

```
win.key.private=C:\Users\jurek\.ssh\id_rsa_jurek (win laptop private key location)
lin.key.private=/media/veracrypt1/id_rsa_hp_jurek  (Linux laptop private key location)
linux.pidemo.dir=/home/pi/pidemo (Raspberry Pi pidemo project directory)
```

## 2. Pi  Directory Structure

On your Pi create a project directory:
```
\home\pi\pidemo
\home\pi\pidemo\dist
\home\pi\pidemo\log
```
Where main \home\pi\pidemo has the following scripts:
```
cleanupbefore.sh
killprocess.sh
startpidemo.sh
```
The cleanupbefore.sh removes old jar and log file. killprocess.sh will terminate pideo all processes on pi.
startpidemo.sh will start new pidemo process from freshly downloaded jar. 
Copy those scripts from project /script directory to pidemo diretory on Pi.



