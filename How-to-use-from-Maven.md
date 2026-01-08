Trigger ant-javacard from Maven using [`maven-antrun-plugin`](https://maven.apache.org/plugins/maven-antrun-plugin/) in your `<build>..</build>` section:
```xml
<plugin>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>3.2.0</version>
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