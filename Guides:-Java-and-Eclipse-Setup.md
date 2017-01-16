This guide will walkthrough the steps necessary to install the latest versions of Java and Eclipse on your local system.

## Install Java 8

You need to make sure you have the latest version of **Java Standard Edition (SE) Development Kit 8** (JDK 8) installed on your system. When downloading, keep in mind:

  - Do NOT download Java 7. We will be using Java 8 in class. There are significant differences between Java 7 and Java 8, and the lecture code may not compile on your system. 

  - Do NOT download Java Enterprise Edition (EE). We will be using the Standard Edition (SE) in class. Java EE is used to create enterprise applications.

  - Do NOT download just the Java Runtime Environment (JRE). The Java Development Kit (JDK) includes the JRE, which is necessary to run Java code. The JDK also includes the Java compiler, which we will need in class.

To install JDK 8, go to: 

  > <http://www.oracle.com/technetwork/java/javase/downloads/index.html> 

Click the JDK download link, accept the license agreement, and download the appropriate file for your system. Run the installer and follow the prompts.

Once done, open a terminal window and verify the version using `java -version` and `javac -version`. The output will be similar to:

```
$ java -version
java version "1.8.0_111"
Java(TM) SE Runtime Environment (build 1.8.0_111-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.111-b14, mixed mode)
$ javac -version
javac 1.8.0_111
```

Note that `$` above indicates the command prompt, and the lines below that are the output.

## Install Eclipse Neon

You need to make sure you have the latest version of **Eclipse Neon (v4.6) IDE for Java Developers** installed on your system. When downloading, keep in mind:

  - Do NOT download Eclipse Mars (v4.5) or Luna (v4.4) as these will differ in look and feel from what is used in class. 

  - Do NOT download the IDE for Java EE Developers, as we are using Java SE in class.

To install Eclipse Neon, go to:

  > <https://www.eclipse.org/downloads/eclipse-packages/>

Click the "Eclipse IDE for Java Developers" download link and install the downloaded file on your system. 

*Mac Users: I recommend you download the `Eclipse.app` file into your Applications folder.*

## Setup Eclipse

There are several more steps you must follow to configure Eclipse for this class. I recommend you go through these steps even if you have a previous Eclipse installation!

### Setup Folders

I recommend you create a `CS 212` folder, and within it create these subfolders:

  - `Workspace`: This will be the folder for your CS 212 Eclipse workspace.
  - `Libraries`: This will be the folder for your CS 212 User Libraries that will be installed in Eclipse.
  - `Repositories`: This will be the folder for your CS 212 GitHub Repositories that will be used for homework and project submission (and in Eclipse).

Eclipse does not behave well when you combine or nest the `Workspace` and `Repositories` folders. Please keep these separate!

### Configure Eclipse

Pending

### Import Lectures

Pending
