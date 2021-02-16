The structure of the cruiser project is as follows:

- cysec_cruiser
  - cysec_platform/cysec_bridge
  - cysec-flatifier
  - lib-framework
  - coach-backup
  - coach-*

The cysec_cruiser pom is the top-level project file. It defines the modules (maven) and the required submodules (git repository) to build the project. All lib-modules require the lib-framework module and the CySeC-flatifier as a dependency. Those are defined in the <dependencyManagement> tag of the cysec_cruiser pom to enable a more fine-grained configuration of the dependencies. However, some dependencies like junit/javax.xml/mockito, which are used for testing, are defined in <dependencies> to propagate down.

A coach module follows the common maven structure with one exception: the flatify directory. This folder contains the coach XML and all files which are referenced as attachments, including the JAR file of the library.

![image](uploads/00dd52cd58d96e9b95011ebd0ccec4e9/image.png)

The final coach file will be placed inside the target folder (unless the default deviates in the coach pom.xml).


# Building a coach
The maven goal package compiles the code, runs tests, and zips the content of the resource into the JAR file with the classes. The resulting jar file is placed into the flatify directory.

## assembly

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-assembly-plugin</artifactId>
    <version>2.4.1</version>
    <configuration>
    <!-- get all project dependencies -->
        <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
        </descriptorRefs>
        <outputDirectory>${project.basedir}/src/flatify</outputDirectory>
        <appendAssemblyId>false</appendAssemblyId>
    </configuration>
    <executions>
        <execution>
            <id>make-assembly</id>
            <!-- bind to the packaging phase -->
            <phase>package</phase>
            <goals>
                <goal>single</goal>
            </goals>
        </execution>
    </executions>
</plugin>

```

## flatify

After the packaging, the goal install runs the flatifying tool, which writes the base64 encoded attachments into the XML. The resulting XML file is available from the target folder.

```

<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>exec-maven-plugin</artifactId>
    <version>1.6.0</version>
    <executions>
        <execution>
            <id>exec command</id>
            <goals>
                <goal>exec</goal>
                </goals>
            <phase>install</phase>
            <configuration>
            <executable>java</executable>
            <arguments>
                <argument>-jar</argument>
                <argument>${project.parent.basedir}/cysec-flatifier/target/flatifier.jar</argument>
                <argument>${project.basedir}/src/flatify</argument>
                <argument>${project.build.directory}/${project.artifactId}.xml</argument>
            </arguments>
         </configuration>
        </execution>
    </executions>
</plugin>

```

Note that the ${project.artifactId} variable needs to match with the coach ID; otherwise, the platform won't be able to find the files. 

```
// from the coach xml
<questionnaire id="lib-subcoach-backup" version="4"...>

// from the pom
<groupId>eu.smesec.library</groupId>
    <artifactId>lib-subcoach-backup</artifactId>
    <packaging>jar</packaging>
    <version>1.0</version>
```

Also, the FQDN of the library class must match with the id from the XML:

```
// from the FirstLibrary.java
package eu.smesec.library.backup;
public class FirstLibrary extends AbstractLib {

<library id="eu.smesec.library.backup.FirstLibrary"></library>
```

Attention: A common pitfall during development is to forget to build the lib-framework from scratch after changes to the framework are made.

## Coach Platform

The created coach can be added to the platform manually or with [CI](#ci).
If you want to add the coach manually, then you have to upload the formerly created XML file to the machine of the platform and follow the instruction described [here](https://gitlab.fhnw.ch/SMESEC/questionnaire-platform/-/wikis/framework/cache#add-a-coach).

## CI
You can find the Jenkins job for CySeC cruiser here: https://wwwtest.smesec.eu/jenkins/job/coach_cruiser/.

A push event to the dev branch of cysec_cruiser triggers a build on Jenkins. This will run the maven goals up to install and then run a Jenkins pipeline that copies the generated XML files to the CySeC "stage" instance. A popular mistake is to forget to bump up the "version" attribute in the coach files. The platform only updates coaches if the version is higher than the currently loaded alternative.