## Java

The default Java is:
```
$ sudo alternatives --display java
java - status is auto.
link currently points to /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.91-7.b14.fc24.x86_64/jre/bin/java
$ java -version
openjdk version "1.8.0_91"

````

## Python

The default python is:
```
# python --version
Python 2.7.11
```

## SELinux

For now, let's use permissive mode. 
```
# setenforce Permissive
# getenforce
Permissive
```

## The CKAN user

Create a CKAN User. The ckan user is created with a shell of /sbin/nologin and a home directory of /usr/lib/ckan to mirror what is shown in the CKAN Deployment documentation.

```
# useradd -m -s /sbin/nologin -d /usr/lib/ckan -c "CKAN User" ckan
```

