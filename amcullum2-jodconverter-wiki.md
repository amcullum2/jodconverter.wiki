Welcome to the jodconverter wiki!

 BuildingFromSource  
Updated Jan 1, 2012 by mirko.na...@gmail.com
Building from source
Subversion Repository
The latest JODConverter source code is available from the Subversion repository. To check out the library do:

svn checkout http://jodconverter.googlecode.com/svn/trunk/jodconverter-core jodconverter-core
To check out the sample webapp:

svn checkout http://jodconverter.googlecode.com/svn/trunk/jodconverter-sample-webapp jodconverter-sample-webapp
Maven Build
JODConverter uses Maven 3 as its build tool, so it can be built in the usual Maven way. A Sigar native library is now required for building (although it's optional at runtime): download the right one for your system from svn.hyperic.org and save it to a local dir.

cd jodconverter-core
mvn -Djava.library.path=/path/to/sigar/lib install
and you should have jodconverter-core-3.0-SNAPSHOT.jar in the target dir.

The OOo installation path can be explicitly specified with e.g.

mvn -Doffice.home=/usr/lib64/libreoffice -Djava.library.path=/path/to/sigar/lib install
If there are test failure, try skipping the tests (not a good practice but because of OOo integration failures may be due to timeout values rather than real issues):

mvn -DskipTests install
You can build a ZIP distribution package containing all library dependencies with:

mvn assembly:single
which should result in a file called jodconverter-core-3.0-SNAPSHOT-dist.zip in the target dir.

Please see the Maven website for more information about Maven.


CONFIGURATION
Configuration Updated Sep 12, 2011 by shervin.asgari@gmail.com
Configuration
When using DefaultOfficeManagerConfiguration, there are a number of settings that can be configured. Some of the default settings used by JODConverter have been chosen because they have a greater chance of working out of the box, but they are not necessarily the optimal ones.

Template Profile Dir
The OfficeManager creates a temporary profile dir for its OOo process, to avoid interfering with e.g. another OOo instance being used by the user.

By default this temporary profile will be a new one created by OOo with its own defaults settings, and relies on the -nofirststartwizard command line option.

You may want to provide a templateProfileDir containing customised settings instead. The OfficeManager will copy such template dir to the temporary profile, so OOo will use the same settings while still keeping the OOo instances separate.

The profile can be customised in OOo by selecting the Tools > Options menu item. Settings that may be worth customising for automated conversions include e.g.

Load/Save > General: you may e.g. want to disable "Save URLs relative to internet" for security reasons
Load/Save > Microsoft Office: these options affect conversions of embedded documents, e.g. an Excel table contained in a Word document. If not enabled, the embedded table will likely be lost when converting the Word document to another format.
Connection Mode
OOo inter-process communication can use either TCP sockets or named pipes. The default is to use a TCP socket, on port 2002.

Named pipes have the advantage of not taking up TCP ports (with their potential security implications), and they are marginally faster. However they require a native library to be loaded by the JVM, and this means having to set the java.library.path system property. That's why it's not the default.

The path that needs to be added to java.library.path is different depending on the platform, but it should be the directory in the OOo installation containing libjpipe. On Linux it's e.g.:

java -Djava.library.path=/opt/openoffice.org/ure/lib ...
while on Windows:

java "-Djava.library.path=C:\Program Files\OpenOffice.org 3\URE\bin" ...
Sigar Process Implementation
Hyperic SIGAR (System Information Gatherer And Reporter), provides a portable and native way of gathering system information.

Its a much more robust way of handling processes, and we recommend users to use this.

If you want to use Sigar in JODConverter, you have to change the ProcessManager and use SigarProcessManager

OfficeManager officeManager = new DefaultOfficeManagerConfiguration()
.setProcessManager(new SigarProcessManager())
.buildOfficeManager();
SIGAR requires native libraries to be run. For example, minimal requirements to use the SIGAR Java API on Windows would be sigar.jar and sigar-x86-winnt.dll

Here is a complete list of native libraries required for your environment:

libsigar-x86-linux.so                                Linux AMD/Intel 32-bit
libsigar-amd64-linux.so                              Linux AMD/Intel 64-bit  
libsigar-ppc-linux.so                                Linux PowerPC 32-bit    
libsigar-ppc64-linux.so                              Linux PowerPC 64-bit    
libsigar-ia64-linux.so                               Linux Itanium 64-bit    
libsigar-s390x-linux.so                              Linux zSeries 64-bit    
sigar-x86-winnt.dll                                  Windows AMD/Intel 32-bit        
sigar-amd64-winnt.dll                                Windows AMD/Intel 64-bit        
libsigar-ppc-aix-5.so                                AIX PowerPC 32-bit      
libsigar-ppc64-aix-5.so                              AIX PowerPC 64-bit      
libsigar-pa-hpux-11.sl                               HP-UX PA-RISC 32-bit    
libsigar-ia64-hpux-11.sl                             HP-UX Itanium 64-bt     
libsigar-sparc-solaris.so                            Solaris Sparc 32-bit    
libsigar-sparc64-solaris.so                          Solaris Sparc 64-bit    
libsigar-x86-solaris.so                              Solaris AMD/Intel 32-bit        
libsigar-amd64-solaris.so                            Solaris AMD/Intel 64-bit        
libsigar-universal-macosx.dylib                      Mac OS X PowerPC/Intel 32-bit   
libsigar-universal64-macosx.dylib                    Mac OS X PowerPC/Intel 64-bit   
libsigar-x86-freebsd-5.so                            FreeBSD 5.x AMD/Intel 32-bit    
libsigar-x86-freebsd-6.so                            FreeBSD 6.x AMD/Intel 64-bit    
libsigar-amd64-freebsd-6.so                          FreeBSD 6.x AMD/Intel 64-bit
For an updated list see here.

Including Sigar in your project
There are two ways to include Sigar in your project

One way is to download Sigar distribution manually from here then unzip the file, and include sigar.jar to the classpath and the appropriate native library to java.library.path

However, if you want a more automatic way of doing it, you can add the following to the pom.xml file, and let maven do it for you:
  <dependency>
    <groupId>org.hyperic</groupId>
    <artifactId>sigar</artifactId>
    <version>1.6.5.132</version>
  </dependency>
  <dependency>
    <groupId>org.hyperic</groupId>
    <artifactId>sigar-dist</artifactId>
    <version>1.6.5.132</version>
    <type>zip</type>
  </dependency>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>2.2</version>
        <executions>
          <execution>
            <id>unpack-dependencies</id>
            <phase>compile</phase>
            <goals>
              <goal>unpack-dependencies</goal>
            </goals>
            <configuration>
              <includes>**/sigar-bin/lib/*</includes>
              <excludes>**/sigar-bin/lib/*jar</excludes>
              <includeGroupIds>org.hyperic</includeGroupIds>
              <includeArtifactIds>sigar-dist</includeArtifactIds>
              <outputDirectory>
                ${project.build.directory}/depends
                <!-- or: ${project.basedir}/depends -->
              </outputDirectory>
              </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
This will create a folder called depends where the native libraries are found. You will need to add this folder to java.library.path.

Comment by project member shervin.asgari@gmail.com, Mar 25, 2010
Use the forums for these types of questions http://groups.google.com/group/jodconverter


 GettingStarted  
Quick Start Guide 
Featured Updated Aug 21, 2011 by mirko.na...@gmail.com
Prerequisites
JODConverter 3.0 requires:

Java 1.5 or later
OpenOffice.org 3.x or LibreOffice
We recommend that you use the latest OpenOffice.org or LibreOffice version.

Command Line
The command line tool provides a good way to check that everything is working, i.e. that you have the right OOo/LibO version installed etc. To convert a document do e.g.:

java -jar lib/jodconverter-core-3.0-beta-4.jar test.odt test.pdf
Note: if all you want is a command line tool, you may also have a look at this Python script. It's smaller, simpler, and easier to customise.

Important: This tool is not intended to support multiple concurrent executions, e.g. being invoked at each web request from a PHP or Ruby app.

Java Code
Here's a basic example of Java code that converts a single document:

    OfficeManager officeManager = new DefaultOfficeManagerConfiguration().buildOfficeManager();
    officeManager.start();

    OfficeDocumentConverter converter = new OfficeDocumentConverter(officeManager);
    converter.convert(new File("test.odt"), new File("test.pdf");
        
    officeManager.stop();
Note that these few lines will actually do quite a few things: start an OOo process that listens on the port 2002, connect to it, tell OOo/LibO to load test.odt, then to save it as pdf, and finally terminate the OOo/LibO process.

Here's another example showing a few configuration options:

    OfficeManager officeManager = new DefaultOfficeManagerConfiguration()
      .setOfficeHome("/usr/lib/openoffice")
      .setConnectionProtocol(OfficeConnectionProtocol.PIPE)
      .setPipeNames("office1", "office2")
      .setTaskExecutionTimeout(30000L)
      .buildOfficeManager();
This officeManager will use the OOo/LibO installation in the specified directory, connecting via named pipes rather than TCP sockets, use a pool of two OOo/LibO processes identified by the given pipe names, and abort any conversion that takes longer than 30 seconds. (Note that using named pipes requires adding a native library to java.library.path; see Configuration for more info.)

Web Applications
A basic example of a web application is available in the Subversion repository, under jodconverter-sample-webapp.

The most important concept is that you should start a single OfficeManager instance when your webapp starts (using a servlet listener, Spring context configuration, or equivalent facility provided by your framework of choice), stop it when your webapp stops, and share it across all requests. The OfficeManager will take care of multi-threading.

Comment by liam.obo...@gmail.com, Feb 20, 2010
The sample web app does not currently provide a web service in the same way that the old jodconverter 2 series did, but it's still possible to use it as such if you want to. The following sample code simulates a POST to the web app. It requires the Pear HTTP_Request2 module.

<?php
require_once 'HTTP/Request2.php';

class DocumentConverterClient {

    var $url = 'http://localhost:8080/converter/converted/document.pdf';

    function convert($inputFile, $outputType) {
        $request = new HTTP_Request2($this->url);
        $request->setMethod(HTTP_Request2::METHOD_POST)
            ->setHeader('Content-Type', 'multipart/form-data')
            ->addPostParameter('outputFormat', $outputType)
            ->setBody($inputData);
        $request->addUpload('inputDocument', $inputFile);

        return $request->send()->getBody();
    }
}

$documentConverter = new DocumentConverterClient();

$inputFile = '/home/elyobo/src/ib/bigppt.ppt';
$outputFile = 'document.pdf';
$outputType = 'pdf';

$outputData = $documentConverter->convert($inputFile, $outputType);
file_put_contents($outputFile, $outputData);
For more assistance on building the web application, see my comment on the BuildingFromSource page.

Comment by project member mirko.na...@gmail.com, Jul 5, 2010
Please use the group for questions: http://groups.google.com/group/jodconverter/


 FAQ  
Frequently Asked Questions Updated Jun 25, 2011 by mirko.na...@gmail.com
Frequently Asked Questions
Note: whenever OpenOffice.org (OOo for short) is mentioned, this can generally be interpreted to include any office suite derived from OOo such as LibreOffice and StarOffice .
Do I really need to install OpenOffice.org in order to use JODConverter?
Yes. In fact, JODConverter simply automates OOo operations; all actual conversions are performed by OOo. Trying to use JODConverter without OOo would be like trying to use say the MySQL JDBC driver without a MySQL database server. If it can't connect to a server, the driver is useless.
Do I really really need to install OpenOffice.org? There's no way to install only a few libraries/DLLs instead?
Yes you do really need a complete OOo installation. At most you can omit Base and a few optional component when installing. (Splitting OOo conversion filters into independent components is one of the goals of an OOo sub-project called ODF Toolkit, but don't hold your breath.)
How well does it convert format X to format Y?
Different people have different requirements/expectations. Why don't you just find out for yourself? Since JODConverter simply automates OOo conversions, you don't even need to install JODConverter to do some tests, you just need OOo. Manually open a document in format X with OOo, and save it as (or export it to) format Y. Voilà! No tricks, no gimmicks.
When converting from format X to Y something in the output is not quite right
As mentioned, JODConverter simply automates OOo conversions. 90% of the problems reported on the JODConverter group are actually OOo problems. Please try performing a manual conversion using OOo alone as explained in the previous answer. If you still get the same incorrect result, then it's clearly an OOo issue. (Note that the reverse is not true. If you get different results that doesn't mean it's clearly a JODConverter issue: it may still be an OOo issue that affects only its headless mode.)
So if it is an OpenOffice.org issue and not a JODConverter one where can I ask for more help?
The OpenOffice.org Forums is probably the best place to start. If you are sure it is a bug then you can report it as such using the OOo issue tracker.
Is there an option to set X (image quality, layout mode, hidden text, etc)?
Guess what? It depends on OOo. Start up Writer, Calc, or Impress, save/export a document in the format you want to convert it to, and see which options OOo provides. Once you've found out which options you want to set you can ask on the group how to automate the same operation.
When converting to HTML using the webapp images are missing
HTML is a bit special. Converting to most other formats results in a single output file, but when converting to HTML OOo generates multiple files: one HTML file plus various image files (OOo puts them in the same directory as the HTML one). The sample webapp has no special support for HTML output (in fact its form page doesn't list HTML as an option), it just does what works for other formats i.e. returns a single file: the HTML one. Hence images are lost. The webapp does not even attempt to provide a solution for this problem, because the exact solution depends on your particular requirements. In some cases you may want to package HTML and images into a ZIP file in order to return a single file. In other cases you may want to copy HTML and images to a public path on your web server to access them directly. In all cases you should think about security implications. It's up to you.
When will the next JODConverter version be released?
The project is maintained entirely on a voluntary basis in the developer's free time, so unfortunately there are no scheduled release dates.

 WhatsNewInVersion3  
What's New in Version 3.0 
Featured Updated Jun 14, 2009 by mirko.na...@gmail.com
New 3.0 Features
Compared to JODConverter 2.x, version 3.0 will be a substantial rewrite of the code. The main focus will be on improving the reliability and scalability of working with an external OOo process. New features will include:

Manage (start/stop/restart) OOo instances from Java
Automatically restart an OOo instance if it crashes
Optionally use a pool of separate OOo instances
Abort conversions that take too long (according to a configurable timeout)
Automatically restart an OOo instance after n conversions (workaround for OOo memory leaks)
Additionally the new architecture will make it easier to use the core JODConverter classes as a generic framework for working with OOo - not just limited to document conversions.

As of beta-3, all of these features have been implemented.