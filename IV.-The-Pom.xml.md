# The Pom.xml

## 1. Pom.xml Overview

The pom will compile the Java sources, will build executable jar, will connect to Pi and run ssh scripts on Pi. Script to stop old pidemo process, the cleanup script of old project files. The pom will then download newly build jar and start pidemo process script on Pi. It will do that from Windows or Linux laptop, depending on your operating system choice.
The only thing you need to manually change in pom.xml is the version number of the project: 
```
 <jar.version>1.3-${timestamp}</jar.version>
```
The timestamp is included to ensure the each build uniqueness. If you use git or svn you can use your version control number with [buildnumber-maven-plugin](https://www.mojohaus.org/buildnumber-maven-plugin/usage.html).

All your system specific properties, are kept in [build.properties](build.properties) file. There is no need to modify any of the scripts (sh) or the pom.xml. 

The following points explain main components and pom functions. You find your pom.xml in the root of the project directory on your laptop.

## 2. Compile and Build
The executable jar is build with a standard plugin:
```
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.0.0</version>
                <configuration>
                    <transformers>
                        <transformer
                                implementation= "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                            <mainClass>inventionsource.com.au.pidemo.PiDemo</mainClass>
                        </transformer>
                    </transformers>
                </configuration>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
```
## 3. Read the Property file.
The following plugin reads the [build.properties](build-properties) file, to find out your system specific properties. The ${basedir} is your pidemo project directory name, where the pom.xml file is.
```
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>properties-maven-plugin</artifactId>
                <version>1.0.0</version>
                <executions>
                    <execution>
                        <phase>initialize</phase>
                        <goals>
                            <goal>read-project-properties</goal>
                        </goals>
                        <configuration>
                            <files>
                                <file>${basedir}/build.properties</file>
                            </files>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
```
## 4. Detect Laptop Operating System.
The following pom plugin is detecting the type of operating system your laptop use and selects the correct script to run.
```
    <profiles>
        <profile>
            <id>Windows</id>
            <activation>
                <os>
                    <family>Windows</family>
                </os>
            </activation>
            <properties>
                <script.executor>powershell.exe</script.executor>
                <script.to.execute>pc2pi_win.ps1</script.to.execute>
                <executor.param>-f</executor.param>
            </properties>
        </profile>
        <profile>
            <id>unix</id>
            <activation>
                <os>
                    <family>unix</family>
                </os>
            </activation>
            <properties>
                <script.executor>bash</script.executor>
                <script.to.execute>pc2pi_linux.sh</script.to.execute>
                <executor.param></executor.param>
            </properties>
        </profile>
    </profiles>
```
The addition parameter: <executor.param>-f</executor.param> is needed for Window10 as powershell needs -f flag in front of script file name to execute. 

Where for Windows powershell pc2pi_win.ps1 is used:
```
echo "Actions on Rspberry pi to install new version: --->pidemo-@JAR.VERSION@.jar<---"
echo "   Kill pidemo process..."
ssh -i @WIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/killprocess.sh pidemo"
echo "   Clean up old files..."
ssh -i @WIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/cleanupbefore.sh"
echo "   SCP new pidemo-@JAR.VERSION@.jar from @BASEDIR@/target/ to @LINUX.PIDEMO.DIR@/dist/..."
scp -C -i @WIN.KEY.PRIVATE@  -r @BASEDIR@/target/pidemo-@JAR.VERSION@.jar pi@192.168.1.39:@LINUX.PIDEMO.DIR@/dist/pidemo-@JAR.VERSION@.jar
echo "   Start new pidemo..."
ssh -i @WIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/startpidemo.sh @JAR.VERSION@"
echo "PiDemo update of @JAR.VERSION@ Done."
```
In case of Linux, pc2pi_linux.sh is used:
```
echo "Actions on Rspberry pi to install new version: ---> pidemo-@JAR.VERSION@.jar<---"
echo "   Kill pidemo process..."
ssh -i @LIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/killprocess.sh pidemo"
echo "   Clean up old files..."
ssh -i @LIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/cleanupbefore.sh"
echo "   Copy new pidemo-@JAR.VERSION@.jar from target/ to @LINUX.PIDEMO.DIR@/dist/..."
scp -C -i @LIN.KEY.PRIVATE@ -r @BASEDIR@/target/pidemo-@JAR.VERSION@.jar pi@192.168.1.39:@LINUX.PIDEMO.DIR@/dist/pidemo-@JAR.VERSION@.jar
echo "   Start new pidemo..."
ssh -i @LIN.KEY.PRIVATE@ pi@192.168.1.39 "@LINUX.PIDEMO.DIR@/startpidemo.sh @JAR.VERSION@"
echo "PiDemo update of @JAR.VERSION@ Done."
```
## 5. Substitute Parameter Key-Values.
The parameters with @ @ around them are key-value substitution parameters e.g. @JAR.VERSION@. 
The process is a bit more convoluted here. For the scripts to be generic, the system specific values are kept in property file (build.properties) and are substituted at run time in set of key place holders @key@ in the filename.org file copies. 
### 5.1 Copy/replace Filename.sh.org Into Filename.sh.
The first step is to copy/replace filename.sh.org into filename.sh with the plugin:
```
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-antrun-plugin</artifactId>
                <version>1.7</version>
                <executions>
                    <execution>
                        <id>copy</id>
                        <phase>verify</phase>
                        <configuration>
                            <target name="copy and rename file ${script.to.execute}.org">
                                <copy overwrite="true" file="${basedir}/${script.to.execute}.org"
                                                       tofile="${basedir}/${script.to.execute}" />
                            </target>
                        </configuration>
                        <goals>
                            <goal>run</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
```
Where ${script.to.execute} holds the name of pc2pi_win.ps1 or pc2pi_linux.sh, depending on the operating system of the laptop. 
### 5.2  Substitute
The second step is to substitute the @key@ with values in ${} kept in pom. 
The following plugin will substitute, in the pc2pi_win.ps1 or in pc2pi_linux.sh, the key - values pairs:
```
            <plugin>
                <groupId>com.google.code.maven-replacer-plugin</groupId>
                <artifactId>maven-replacer-plugin</artifactId>
                <version>1.3.5</version>
                <executions>
                    <execution>
                        <id>replaceTokens</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>replace</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <file>${script.to.execute}</file>
                    <replacements>
                        <replacement>
                            <token>@JAR.VERSION@</token>
                            <value>${jar.version}</value>
                        </replacement>
                        <replacement>
                            <token>@LINUX.PIDEMO.DIR@</token>
                            <value>${linux.pidemo.dir}</value>
                        </replacement><replacement>
                            <token>@BASEDIR@</token>
                            <value>${escapedProject.basedir}</value>
                        </replacement>
                        <replacement>
                            <token>@WIN.KEY.PRIVATE@</token>
                            <value>${win.key.private}</value>
                        </replacement>
                        <replacement>
                            <token>@LIN.KEY.PRIVATE@</token>
                            <value>${lin.key.private}</value>
                        </replacement>
                    </replacements>
                </configuration>
            </plugin>
```
### 5.3 Execute Script 
After the substitution the script file is executed by pom plugin:
```
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>1.6.0</version>
                <executions>
                    <execution>
                        <phase>install</phase>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                        <configuration>
                            <executable>${script.executor}</executable>
                            <commandlineArgs>${executor.param} ${script.to.execute}</commandlineArgs>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
```
Both scripts (Windows ps1 and Linux sh) perform the same actions: 1. stop the old pidemo process on Pi, 2. cleanup old files, 3.ssh copy new jar to Pi and 4. start new pidemo process.

## 6 Job Done. 
On your laptop change to pidemo project root directory. Open a system terminal. Invoke from command line:
```
$>mvn install
```