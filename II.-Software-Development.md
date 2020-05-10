# Software Development

## 1. Create Project in Your IDE

Clone the github's https://github.com/jurek1oo/RaspberryPiJavaDemo repo into the project directory.

In IDE refresh the project pom.xml and reload the dependencies. 

In the project root directory, copy the build.properties.example to build.properties. Open build.properties and change the key values to your system parameters:
```
# (win laptop private key location)
win.key.private=C:\Users\jurek\.ssh\id_rsa_jurek 
#(Linux laptop private key location)
lin.key.private=/media/veracrypt1/id_rsa_hp_jurek  
# (Raspberry Pi pidemo project directory)
linux.pidemo.dir=/home/pi/pidemo 
```
## 2. Raspberry Pi Directory Structure

Ssh to your Raspberry Pi as pi user, without the password, using RSA private keys on your laptop. On Pi create a project directory, with sub directories:
```
/home/pi/pidemo
/home/pi/pidemo/dist
/home/pi/pidemo/log
```
```
/home/pi/pidemo/cleanupbefore.sh
/home/pi/pidemo/killprocess.sh
/home/pi/pidemo/startpidemo.sh
/home/pi/pidemo/dist/pidemo-1.04-20200510_04_06.jar
/home/pi/pidemo/dist/log4j2My.xml
/home/pi/pidemo/log/pidemo.log
```
Manually you need to copy from laptop to Pi the three script files, and log4j2My.xml file. Other files will be created by pom.

Copy those scripts from the laptop project/script directory to /home/pi/pidemo directory on Pi.

You can change log level and log location in log4j2My.xml. By default, the log file pidemo.log is written do \home\pi\pidemo\log directory.

The main \home\pi\pidemo directory contains the following scripts. You do not need to modify scripts. 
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

## 3. The Development Core.
The core of the whole development process is maven pom.xml file, in the root of the project directory of your laptop.

If you understand how the pom operates, you got it all. You use your IDE to edit/instant compile the Java files. You can use IDE to start maven as well. The bottom line is, you need to understand the [pom.xml](The-Pom.xml) structure and functions.

## 3. Giving It A Go.
Once you have setup the public/private rsa keys between your laptop and Raspberry Pi, and configured Pi directories and files, you are ready to try the whole system.

I would open a terminal on your laptop and check your maven:
```
$>mvn -version
```
I got this response:
```
Apache Maven 3.6.0
Maven home: /usr/share/maven
Java version: 13.0.2, vendor: Oracle Corporation, runtime: /usr/lib/jvm/java-13-oracle
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "5.3.0-51-generic", arch: "amd64", family: "unix"
```
If you do not have maven on your laptop, you need to install it.
Windows 10 - http://techieroop.com/how-to-install-maven-on-windows-10/
Ubuntu - https://linuxize.com/post/how-to-install-apache-maven-on-ubuntu-18-04/

Now try the whole lot:
```
$> mvn install
```
I get this successful response:
```
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by com.google.inject.internal.cglib.core.$ReflectUtils$1 (file:/usr/share/maven/lib/guice.jar) to method java.lang.ClassLoader.defineClass(java.lang.String,byte[],int,int,java.security.ProtectionDomain)
WARNING: Please consider reporting this to the maintainers of com.google.inject.internal.cglib.core.$ReflectUtils$1
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
[INFO] Scanning for projects...
[WARNING] 
[WARNING] Some problems were encountered while building the effective model for inventionsource.com.au:pidemo:jar:1.04-20200510_04_06
[WARNING] 'version' contains an expression but should be a constant. @ inventionsource.com.au:pidemo:${jar.version}, /media/jurek/My-Passport/ideaprojectpub/pidemo/pom.xml, line 20, column 14
[WARNING] 
[WARNING] It is highly recommended to fix these problems because they threaten the stability of your build.
[WARNING] 
[WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
[WARNING] 
[INFO] 
[INFO] -------------------< inventionsource.com.au:pidemo >--------------------
[INFO] Building pidemo 1.04-20200510_04_06
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- build-helper-maven-plugin:3.1.0:regex-property (escape-baskslashes) @ pidemo ---
[INFO] No match to regex '\\' found in '/media/jurek/My-Passport/ideaprojectpub/pidemo'. The initial value '/media/jurek/My-Passport/ideaprojectpub/pidemo' is left as-is...
[INFO] 
[INFO] --- properties-maven-plugin:1.0.0:read-project-properties (default) @ pidemo ---
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ pidemo ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ pidemo ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ pidemo ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /media/jurek/My-Passport/ideaprojectpub/pidemo/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ pidemo ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ pidemo ---
[INFO] No tests to run.
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ pidemo ---
[INFO] Building jar: /media/jurek/My-Passport/ideaprojectpub/pidemo/target/pidemo-1.04-20200510_04_06.jar
[INFO] 
[INFO] --- maven-shade-plugin:3.0.0:shade (default) @ pidemo ---
[INFO] Including org.apache.logging.log4j:log4j-api:jar:2.6.1 in the shaded jar.
[INFO] Including org.apache.logging.log4j:log4j-core:jar:2.6.1 in the shaded jar.
[INFO] Including com.pi4j:pi4j-core:jar:1.2 in the shaded jar.
[INFO] Including com.pi4j:pi4j-gpio-extension:jar:1.2 in the shaded jar.
[INFO] Including com.pi4j:pi4j-device:jar:1.2 in the shaded jar.
[INFO] Including com.pi4j:pi4j-example:jar:1.2 in the shaded jar.
[INFO] Including org.apache.maven.plugins:maven-clean-plugin:jar:2.4.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-plugin-api:jar:2.0.6 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-utils:jar:2.0.5 in the shaded jar.
[INFO] Including org.apache.maven.plugins:maven-source-plugin:jar:2.4 in the shaded jar.
[INFO] Including org.apache.maven:maven-model:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-artifact:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-project:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-settings:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-profile:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-artifact-manager:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-repository-metadata:jar:2.2.1 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-provider-api:jar:1.0-beta-6 in the shaded jar.
[INFO] Including backport-util-concurrent:backport-util-concurrent:jar:3.1 in the shaded jar.
[INFO] Including org.apache.maven:maven-plugin-registry:jar:2.2.1 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-interpolation:jar:1.11 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-container-default:jar:1.0-alpha-9-stable-1 in the shaded jar.
[INFO] Including junit:junit:jar:3.8.1 in the shaded jar.
[INFO] Including classworlds:classworlds:jar:1.1-alpha-2 in the shaded jar.
[INFO] Including org.apache.maven:maven-archiver:jar:2.5 in the shaded jar.
[INFO] Including org.apache.maven:maven-core:jar:2.0.6 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-file:jar:1.0-beta-2 in the shaded jar.
[INFO] Including org.apache.maven:maven-plugin-parameter-documenter:jar:2.0.6 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-http-lightweight:jar:1.0-beta-2 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-http-shared:jar:1.0-beta-2 in the shaded jar.
[INFO] Including jtidy:jtidy:jar:4aug2000r7-dev in the shaded jar.
[INFO] Including xml-apis:xml-apis:jar:1.0.b2 in the shaded jar.
[INFO] Including org.apache.maven.reporting:maven-reporting-api:jar:2.0.6 in the shaded jar.
[INFO] Including org.apache.maven.doxia:doxia-sink-api:jar:1.0-alpha-7 in the shaded jar.
[INFO] Including org.apache.maven:maven-error-diagnostics:jar:2.0.6 in the shaded jar.
[INFO] Including commons-cli:commons-cli:jar:1.0 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-ssh-external:jar:1.0-beta-2 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-ssh-common:jar:1.0-beta-2 in the shaded jar.
[INFO] Including org.apache.maven:maven-plugin-descriptor:jar:2.0.6 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-interactivity-api:jar:1.0-alpha-4 in the shaded jar.
[INFO] Including org.apache.maven:maven-monitor:jar:2.0.6 in the shaded jar.
[INFO] Including org.apache.maven.wagon:wagon-ssh:jar:1.0-beta-2 in the shaded jar.
[INFO] Including com.jcraft:jsch:jar:0.1.27 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-archiver:jar:2.6.3 in the shaded jar.
[INFO] Including org.codehaus.plexus:plexus-io:jar:2.1.3 in the shaded jar.
[INFO] Including org.apache.commons:commons-compress:jar:1.8.1 in the shaded jar.
[WARNING] xml-apis-1.0.b2.jar, jtidy-4aug2000r7-dev.jar define 35 overlapping classes: 
[WARNING]   - org.xml.sax.InputSource
[WARNING]   - org.xml.sax.HandlerBase
[WARNING]   - org.w3c.dom.ProcessingInstruction
[WARNING]   - org.xml.sax.SAXNotSupportedException
[WARNING]   - org.w3c.dom.NamedNodeMap
[WARNING]   - org.xml.sax.Parser
[WARNING]   - org.w3c.dom.Element
[WARNING]   - org.w3c.dom.Entity
[WARNING]   - org.w3c.dom.Node
[WARNING]   - org.xml.sax.ErrorHandler
[WARNING]   - 25 more...
[WARNING] maven-shade-plugin has detected that some class files are
[WARNING] present in two or more JARs. When this happens, only one
[WARNING] single version of the class is copied to the uber jar.
[WARNING] Usually this is not harmful and you can skip these warnings,
[WARNING] otherwise try to manually exclude artifacts based on
[WARNING] mvn dependency:tree -Ddetail=true and the above output.
[WARNING] See http://maven.apache.org/plugins/maven-shade-plugin/
[INFO] Replacing original artifact with shaded artifact.
[INFO] Replacing /media/jurek/My-Passport/ideaprojectpub/pidemo/target/pidemo-1.04-20200510_04_06.jar with /media/jurek/My-Passport/ideaprojectpub/pidemo/target/pidemo-1.04-20200510_04_06-shaded.jar
[INFO] Dependency-reduced POM written at: /media/jurek/My-Passport/ideaprojectpub/pidemo/dependency-reduced-pom.xml
[INFO] 
[INFO] --- maven-antrun-plugin:1.7:run (copy) @ pidemo ---
[INFO] Executing tasks

copy and rename file pc2pi_linux.sh.org:
     [copy] Copying 1 file to /media/jurek/My-Passport/ideaprojectpub/pidemo
[INFO] Executed tasks
[INFO] 
[INFO] --- maven-replacer-plugin:1.3.5:replace (replaceTokens) @ pidemo ---
[INFO] Replacing content in /media/jurek/My-Passport/ideaprojectpub/pidemo/pc2pi_linux.sh
[INFO] Outputting to: /media/jurek/My-Passport/ideaprojectpub/pidemo/pc2pi_linux.sh
[INFO] 
[INFO] --- maven-install-plugin:2.4:install (default-install) @ pidemo ---
[INFO] Installing /media/jurek/My-Passport/ideaprojectpub/pidemo/target/pidemo-1.04-20200510_04_06.jar to /home/jurek/.m2/repository/inventionsource/com/au/pidemo/1.04-20200510_04_06/pidemo-1.04-20200510_04_06.jar
[INFO] Installing /media/jurek/My-Passport/ideaprojectpub/pidemo/dependency-reduced-pom.xml to /home/jurek/.m2/repository/inventionsource/com/au/pidemo/1.04-20200510_04_06/pidemo-1.04-20200510_04_06.pom
[INFO] 
[INFO] --- exec-maven-plugin:1.6.0:exec (default) @ pidemo ---
Actions on Rspberry pi to install new version: ---> pidemo-1.04-20200510_04_06.jar<---
   Kill pidemo process...
Nothing to kill.
   Clean up old files...
Remove old /home/pi/pidemo/dist/pidemo-*.jar
Remove old /home/pi/pidemo/log/pidemo.log.
   Copy new pidemo-1.04-20200510_04_06.jar from target/ to /home/pi/pidemo/dist/...
   Start new pidemo...
INFO  | 2020-05-10 11:06:37 | [main] pidemo.PiDemo (PiDemo.java:40) - Starting pidemo Version: 1.04-20200510_04_06 <---------------------------
INFO  | 2020-05-10 11:06:38 | [main] pidemo.PiDemo (PiDemo.java:60) - Added output pins: outYellowPin27 : outGreenPin25
INFO  | 2020-05-10 11:06:38 | [main] pidemo.PiDemo (PiDemo.java:65) - Added input pin: inPin22
INFO  | 2020-05-10 11:06:38 | [main] pidemo.PiDemo (PiDemo.java:67) - setDebounce(1000) on: inPin22
INFO  | 2020-05-10 11:06:38 | [main] pidemo.PiDemo (PiDemo.java:68) - ------------------------- Output/Input Pins setup done. --------------------------------------
INFO  | 2020-05-10 11:06:38 | [main] pidemo.PiDemo (PiDemo.java:75) - addListener to Input pin: inPin22

```
The last bit, after 'Start new pidemo...' is the pidemo process output, running on Raspberry Pi. This is the log4j console output, the same you see in log file /home/pi/pidemo/log/pidemo.log

Good luck, Jurek 2020-May Phuket Thailand

With any issues let me know:
jurek@inventionsource.com.au




