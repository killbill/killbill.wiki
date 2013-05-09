# With Maven

The following `pom.xml` and `assembly.xml` show how to package Kill Bill server, OSGI plugins, Java and Ruby Kill Bill plugins into a deployable `tar.gz`.

Once unpacked, you can start Kill Bill using the following command line:
```bash
java \
  -Dcom.ning.jetty.jdbi.url=jdbc:mysql://127.0.0.1:3306/killbill_db \
  -Dcom.ning.jetty.jdbi.user=killbill_user \
  -Dcom.ning.jetty.jdbi.password=killbill_password \
  -Dkillbill.osgi.bundle.install.dir=bundles
  -jar lib/killbill-server-*-jetty-console.war
```

## pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.acme</groupId>
    <artifactId>killbill-server-with-plugins</artifactId>
    <packaging>pom</packaging>
    <version>1.0.0-SNAPSHOT</version>
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <killbill.version>0.1.76</killbill.version>
        <killbill-zuora-plugin.version>1.0.22</killbill-zuora-plugin.version>
        <killbill-litle-plugin.version>1.0.2</killbill-litle-plugin.version>
        <killbill-paypal-express-plugin.version>1.0.2</killbill-paypal-express-plugin.version>
    </properties>
    <dependencies>
        <!-- Kill Bill server -->
        <dependency>
            <groupId>com.ning.billing</groupId>
            <artifactId>killbill-server</artifactId>
            <version>${killbill.version}</version>
            <classifier>jetty-console</classifier>
            <type>war</type>
        </dependency>
        <!-- Java plugins -->
        <dependency>
            <groupId>com.ning.killbill</groupId>
            <artifactId>zuora-plugin</artifactId>
            <version>${killbill-zuora-plugin.version}</version>
            <type>tar.gz</type>
        </dependency>
        <!-- Ruby plugins -->
        <dependency>
            <groupId>com.ning.killbill.ruby</groupId>
            <artifactId>litle-plugin</artifactId>
            <version>${killbill-litle-plugin.version}</version>
            <type>tar.gz</type>
        </dependency>
        <dependency>
            <groupId>com.ning.killbill.ruby</groupId>
            <artifactId>paypal-express-plugin</artifactId>
            <version>${killbill-paypal-express-plugin.version}</version>
            <type>tar.gz</type>
        </dependency>
        <!-- Platform plugins -->
        <dependency>
            <groupId>com.ning.billing</groupId>
            <artifactId>killbill-osgi-bundles-defaultbundles</artifactId>
            <version>${killbill.version}</version>
            <type>tar.gz</type>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <version>2.7</version>
                <executions>
                    <execution>
                        <id>prepare-ruby-plugins-structure</id>
                        <phase>prepare-package</phase>
                        <goals>
                            <goal>unpack</goal>
                        </goals>
                        <configuration>
                            <artifactItems>
                                <artifactItem>
                                    <groupId>com.ning.killbill.ruby</groupId>
                                    <artifactId>litle-plugin</artifactId>
                                    <version>${killbill-litle-plugin.version}</version>
                                    <type>tar.gz</type>
                                    <outputDirectory>${project.build.directory}/killbill-litle-plugin</outputDirectory>
                                </artifactItem>
                                <artifactItem>
                                    <groupId>com.ning.killbill.ruby</groupId>
                                    <artifactId>paypal-express-plugin</artifactId>
                                    <version>${killbill-paypal-express-plugin.version}</version>
                                    <type>tar.gz</type>
                                    <outputDirectory>${project.build.directory}/killbill-paypal-express-plugin</outputDirectory>
                                </artifactItem>
                            </artifactItems>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-antrun-plugin</artifactId>
                <version>1.7</version>
                <executions>
                    <execution>
                        <id>copy-ruby-plugins-to-final-package-directory</id>
                        <phase>package</phase>
                        <goals>
                            <goal>run</goal>
                        </goals>
                        <configuration>
                            <target>
                                <copy todir="${project.build.directory}/plugins">
                                    <fileset dir="${project.build.directory}/killbill-litle-plugin"
                                             includes="**/*"/>
                                    <cutdirsmapper dirs="1"/>
                                </copy>
                                <copy todir="${project.build.directory}/plugins">
                                    <fileset dir="${project.build.directory}/killbill-paypal-express-plugin"
                                             includes="**/*"/>
                                    <cutdirsmapper dirs="1"/>
                                </copy>
                            </target>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.4</version>
                <executions>
                    <execution>
                        <id>assemble-killbill-server-with-plugins</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                        <configuration>
                            <appendAssemblyId>false</appendAssemblyId>
                            <descriptors>
                                <descriptor>assembly.xml</descriptor>
                            </descriptors>
                            <tarLongFileMode>gnu</tarLongFileMode>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

## assembly.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<assembly>
    <id>killbill-server-with-plugins</id>
    <formats>
        <format>tar.gz</format>
    </formats>
    <includeBaseDirectory>false</includeBaseDirectory>
    <fileSets>
        <!-- Ruby plugins -->
        <fileSet>
            <directory>${project.build.directory}/plugins</directory>
            <outputDirectory>bundles/plugins/ruby/</outputDirectory>
            <fileMode>0755</fileMode>
            <directoryMode>0755</directoryMode>
        </fileSet>
    </fileSets>
    <dependencySets>
        <!-- Kill Bill server -->
        <dependencySet>
            <useProjectArtifact>false</useProjectArtifact>
            <outputDirectory>lib/</outputDirectory>
            <includes>
                <include>*:*:*</include>
            </includes>
            <excludes>
                <exclude>*:*:tar.gz</exclude>
            </excludes>
            <useTransitiveDependencies>false</useTransitiveDependencies>
            <unpack>false</unpack>
            <fileMode>0644</fileMode>
            <directoryMode>0755</directoryMode>
        </dependencySet>
        <!-- Java plugins -->
        <dependencySet>
            <useProjectArtifact>false</useProjectArtifact>
            <outputDirectory>bundles/plugins</outputDirectory>
            <includes>
                <include>*:*:tar.gz</include>
            </includes>
            <excludes>
                <exclude>com.ning.billing:killbill-osgi-bundles-defaultbundles:tar.gz</exclude>
            </excludes>
            <useTransitiveDependencies>false</useTransitiveDependencies>
            <unpack>true</unpack>
            <fileMode>0644</fileMode>
            <directoryMode>0755</directoryMode>
        </dependencySet>
        <!-- Platform plugins -->
        <dependencySet>
            <useProjectArtifact>false</useProjectArtifact>
            <outputDirectory>bundles/platform</outputDirectory>
            <includes>
                <include>com.ning.billing:killbill-osgi-bundles-defaultbundles:tar.gz</include>
            </includes>
            <useTransitiveDependencies>false</useTransitiveDependencies>
            <unpack>true</unpack>
            <fileMode>0644</fileMode>
            <directoryMode>0755</directoryMode>
        </dependencySet>
    </dependencySets>
</assembly>
```