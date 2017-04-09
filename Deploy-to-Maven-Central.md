Probably a not fully complete guide how to add a repository to Maven Central

## Register on OSSRH
If you don't have and account then create a new one: https://issues.sonatype.org/secure/Signup!default.jspa

## .m2/settings.xml
Edit you local .m2/settings.xml file and add your OSSRH credentials
    
```xml
<servers>
	<server>
		<id>ossrh</id>
		<username>JIRA_USERNAME</username>
		<password>JIRA_PASSWORD</password>
	</server>
</servers>
```

## Issue a new repository request 
1. In case your namespace is not registered on maven central you need to create a new issue (new project).  
1. In order to enable the namespace you need to prove you are the corresponding domain owner.  
1. Once the namespace is approved you are ready to go.

## Create GPG key pair
For GPG signing install gpg2:
```xml
    brew instal gpg2
```

Generate new key pair:
```xml
    gpg2 --gen-key
```

Exporting keys:
```xml
   gpg2 --export-secret-keys -a Zandero > zandero.private  
   gpg2 --export -a Zandero > zandero.public 
```

Importing keys:
```xml
   gpg2 --import public.key  
   gpg2 --allow-secret-key-import --import private.key
```
            
Set GPG key name in pom.xml to "Zandero" and set passphrase for private key in .m2/settings.xml:

```xml
<profiles>
	<profile>
		<id>ossrh</id>
		<activation>
			<activeByDefault>true</activeByDefault>
		</activation>
		<properties>
			<gpg.executable>gpg2</gpg.executable>
			<gpg.passphrase>KEY-PASSPHRASE</gpg.passphrase>
		</properties>
	</profile>
</profiles>
```

## Add public key to a key server
Upload public key to a key server (http://pgp.mit.edu/) if not already present

```xml
    gpg --keyserver http://pgp.mit.edu --send-keys KEY_ID  
    gpg --keyserver hkp://keyserver.ubuntu.com --send-keys KEY_ID  
```

Check if key is present
```xml
    gpg --keyserver hkp://pgp.mit.edu --recv-keys KEY_ID  
```

## Prepare pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <artifactId>YOUR ARTIFACT</artifactId>
    <groupId>NAMESPACE</groupId>
    <version>VERSION</version>
    <packaging>jar</packaging>

    <name>NAME</name>
    <description>DESCRIPTION</description>
    <url>DOMAIN_URL</url>
    <inceptionYear>YEAR_OF_FIRST_RELEASE</inceptionYear>

    <licenses>
        <license>
            <name>Apache License, Version 2.0</name>
            <url>http://www.apache.org/licenses/LICENSE-2.0.txt</url>
            <distribution>repo</distribution>
        </license>
    </licenses>

    <scm>
        <url>GIT_URL</url>
        <connection>GIT_SCM_URL</connection> <!-- scm:git:git://github.com/Zandero/utils.git -->
        <developerConnection>GIT_USER_SCM_URL</developerConnection> <!-- scm:git:git@github.com/Zandero/utils.git -->
    </scm>

    <developers>
        <developer>
            <name>YOUR_NAME</name>
            <email>YOUR_EMAIL</email>
            <id>YOUR_GIT_USERNAME</id>
        </developer>
    </developers>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>

        <project.encoding>UTF-8</project.encoding>
        <project.build.sourceEncoding>${project.encoding}</project.build.sourceEncoding>

        <timestamp>${maven.build.timestamp}</timestamp>
        <maven.build.timestamp.format>yyyy-MM-dd HH:mm</maven.build.timestamp.format>

    </properties>

    <dependencies>

    </dependencies>

    <distributionManagement>
        <!-- Repository for snapshots -->
        <snapshotRepository>
            <id>ossrh</id>
            <url>https://oss.sonatype.org/content/repositories/snapshots</url>
        </snapshotRepository>

        <!-- Repository for releases -->
        <repository>
            <id>nexus-releases</id>
            <name>Nexus Release Repository</name>
            <url>http://oss.sonatype.org/service/local/staging/deploy/maven2/</url>
        </repository>
    </distributionManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.5.1</version>
                <configuration>
                    <encoding>UTF-8</encoding>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.sonatype.plugins</groupId>
                <artifactId>nexus-staging-maven-plugin</artifactId>
                <version>1.6.6</version>
                <extensions>true</extensions>
                <configuration>
                    <!-- for production deployment -->
                    <serverId>ossrh</serverId>
                    <nexusUrl>https://oss.sonatype.org/</nexusUrl>
                    <!-- end for production deployment -->
                    <!-- for local deployment -->
                    <!-- <serverId>local_deployment</serverId> -->
                    <!-- end of for local deployment -->
                    <autoReleaseAfterClose>true</autoReleaseAfterClose>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-source-plugin</artifactId>
                <version>3.0.0</version>
                <executions>
                    <execution>
                        <id>attach-sources</id>
                        <goals>
                            <goal>jar-no-fork</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>2.10.3</version>
                <executions>
                    <execution>
                        <id>attach-javadocs</id>
                        <goals>
                            <goal>jar</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-gpg-plugin</artifactId>
                <version>1.6</version>
                <executions>
                    <execution>
                        <id>sign-artifacts</id>
                        <phase>verify</phase>
                        <goals>
                            <goal>sign</goal>
                        </goals>
                        <configuration>
                            <keyname>YOUR_KEY_NAME</keyname>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

</project>
```

## Deploy 
Deploy with command:

```xml
    mvn deploy
```