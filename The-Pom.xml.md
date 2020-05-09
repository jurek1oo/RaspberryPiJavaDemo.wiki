# The Pom.xml

## 1. Pom.xml Overview

The pom will compile the Java sources, create executable jar, connect to Pi and run ssh scripts on Pi to cleanup old project process and files on Pi, the pom.xml will download newly build jar and start it on Pi. It will do that on Windows laptop or Linux, depending on your laptop choice.

The pom is using plugin to read [build.properties](build-properties) file to find your system specific properties. The ${basedir} is your pidemo project directory name.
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

