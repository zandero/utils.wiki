# Deploy to Maven Central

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
In case your namespace is not registered on maven central you need to create a new issue (new project).  
In order to enable the namespace you need to prove you are the corresponding domain owner.  
Once the namespace is approved you are ready to go.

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

## Deploy 
Deploy with command:

```xml
    mvn deploy
```