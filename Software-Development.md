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

## 2. Raspberry Pi Directory Structure

On your Pi create a project directory, with sub directories:
```
\home\pi\pidemo
\home\pi\pidemo\dist
\home\pi\pidemo\log
```
The \home\pi\pidemo\dist has the jar executable file and log4j log4j2My.xml config file.
The \home\pi\pidemo\log has the log4j log file pidemo.log.

The main \home\pi\pidemo directory contains the following scripts:
```
cleanupbefore.sh
  ----------------------------------------------------------
#!/bin/bash
echo "Remove old /home/pi/pidemo/dist/pidemo-*.jar"
rm -rf /home/pi/pidemo/dist/pidemo-*.jar
echo "Remove old /home/pi/pidemo/log/pidemo.log."
rm -rf /home/pi/pidemo/log/pidemo.log
  ----------------------------------------------------------
killprocess.sh
  ----------------------------------------------------------
#!/bin/bash
if [ -z "$1" ]
then
  read -p "Enter process name : " process_name
else
  process_name=$1
fi
if ps -ef | grep -v grep | grep -v killprocess.sh | grep $process_name
then
   ps -ef | grep -v grep | grep -v killprocess.sh | grep $process_name  | awk '{print $2}' | xargs kill -9 $2 ;
   echo "Is still running: ";
   ps -ef | grep -v grep | grep -v killprocess.sh | grep $process_name;
else
   echo "Nothing to kill.";
fi
  ----------------------------------------------------------
startpidemo.sh
  ----------------------------------------------------------
#!/bin/bash
export distdir=/home/pi/pidemo/dist
echo "   Start PiDemo process..."
/usr/bin/java -Dlog4j.configurationFile="$distdir/log4j2My.xml" -cp $distdir/pidemo-$1.jar inventionsource.com.au.pidemo.PiDemo
  ----------------------------------------------------------
```
The cleanupbefore.sh removes old jar and log file. killprocess.sh will terminate all pidemo processes on Pi.
startpidemo.sh will start new pidemo process from a freshly downloaded jar. 
Copy those scripts from the laptop project/script directory to pidemo directory on Pi.

## 3. [The Pom.xml](The-pom.xml)




