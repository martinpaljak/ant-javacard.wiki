# ant-javacard with Maven
With [`maven-antrun-plugin`](https://maven.apache.org/plugins/maven-antrun-plugin/) in your `<build>..</build>` section:
```xml
            <plugin>
                <artifactId>maven-antrun-plugin</artifactId>
                <version>1.8</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <configuration>
                            <target>
                                <ant antfile="build.xml" inheritAll="false"/>
                            </target>
                        </configuration>
                        <goals>
                            <goal>run</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
```