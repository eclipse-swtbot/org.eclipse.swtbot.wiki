# Environment requirements

On Mac and Windows, you can only run SWTBot tests in the main UI
session, and you have to wait for tests to finish before you can keep on
working. On Linux, you need to have a X session started with a Window
Manager. GTK must be installed.

## Locally

### Linux hints

#### use another DISPLAY to save time

SWTBot requires tested application to have focus in order to work well.
If it happens on the DISPLAY you're working on, then you have to wait
for tests to end before you can go on working. It's a waste of time. On
Linux, you can run your test on another DISPLAY, so you can keep on
working while tests are running. You can use **Xephyr** for that, since
it allows you to see what is happening in another window. You'll also
need to have a Window Manager started on this Xephyr. we recommand to
run **metacity**.

    $ Xephyr -screen 1024x768 :51 &
    $ export DISPLAY=:51
    $ metacity --sm-disable --replace &
    $ ...command that runs SWTBot tests...

The DISPLAY can be set from Eclipse Run configuration, in the
Environment tab.

## On Jenkins

### Linux hints

  - Use [Xvnc](https://wiki.jenkins-ci.org/display/JENKINS/Xvnc+Plugin)
    or [Xvfb](https://wiki.jenkins-ci.org/display/JENKINS/Xvfb+Plugin)
    Jenkins plugin in you job to start on X session on a new DISPLAY. It
    is recommended to use **Xvnc** as Xvnc would allow you to connect to
    the remote desktop where application is running using a VNC client.
    This can be very helpful when it comes to debugging tests that fail
    only in remote environment.
  - Invoke a "Shell build step" to start a window manager: *metacity* is
    recommended, some other may work too, but the oldest ones (such as
    twm) are known to make some tests failing

### Windows hints

  - Do Not install Jenkins as a service: it causes focus issues that
    prevent SWTBot from working well.

## On Travis

[Travis-CI](http://travis-ci.org) is a popular hosted
continuous-integration server. Builds are normally run in an
Ubuntu-based container. Like Jenkins, running SWT-based tests requires
[setting up
Xvfb](https://docs.travis-ci.com/user/gui-and-headless-browsers/#Using-xvfb-to-Run-Tests-That-Require-a-GUI)
and a window manager. The [GitHub-Flavoured Markup Viewer for
Eclipse](https://github.com/satyagraha/gfm_viewer/) has a nice
[.travis.xml](https://github.com/satyagraha/gfm_viewer/blob/master/.travis.yml).

# On a plain SWT application

In case you're only using SWT out of Eclipse RCP framework, you can run
your tests automatically by relying on the utilities provided by JUnit.
Just start your SWTBot tests similarly to any JUnit test, and it should
work. SWTBot tests must be run in a standard thread (not in the SWT
UIThread). This is the default JUnit behavior.

# On a plugin project project with Maven and Tycho

Tycho tests can be run in SWTBot as normal surefire test. First, you
need to make sure SWTBot bundles are available in your [target
platform](Tycho/Target_Platform#Target_platform_configuration "wikilink").
Then, the only difference is SWTBot requires
**<useUIHarness>true</useUIHarness>** and
**<useUIThread>false</useUIThread>**

``` xml
<build>
    <plugins>
        <plugin>
            <groupId>org.eclipse.tycho</groupId>
            <artifactId>tycho-surefire-plugin</artifactId>
            <version>${tycho.version}</version>
            <configuration>
              <useUIHarness>true</useUIHarness>
              <useUIThread>false</useUIThread>
              <product>org.eclipse.sdk.ide</product>
              <application>org.eclipse.ui.ide.workbench</application>
            </configuration>
        </plugin>
    </plugins>
</build>
```

Debug can be enabled using the tycho-surefire-plugin
[-DdebugPort](http://www.eclipse.org/tycho/sitedocs/tycho-surefire/tycho-surefire-plugin/test-mojo.html#debugPort)
flag on command-line.

Examples:

  - Eclipse EGit is running swtbot tests using Maven 3.0 and Tycho :
      - <http://wiki.eclipse.org/EGit/Contributor_Guide#During_Maven_Build>
      - [pom.xml for egit ui test
        bundle](http://git.eclipse.org/c/egit/egit.git/tree/org.eclipse.egit.ui.test/pom.xml)
      - [egit parent
        pom.xml](http://egit.eclipse.org/w/?p=egit.git;a=blob;f=pom.xml;h=df22dd38eb89f40d05d01f7caf9233bda5706d0f;hb=da053e043f3224c714774746f1f3aa9f639e3fe1)

# On an existing RCP application, with Ant or Command-Line

SWTBot allows for tests to be executed from ant or command-line. Here
are some steps that you need to perform in order to run tests in a
'headless' way.

In order to run test from command-line, here is the generic process:

1.  Install SWTBot in the application you want to test (see
    [\#Installing headless Testing
    Framework](#Installing_headless_Testing_Framework "wikilink"))
2.  Install your tests into the application you want to test (see
    [\#Installing your SWTBot test
    plugin](#Installing_your_SWTBot_test_plugin "wikilink"))
3.  Running the test on the application (see
    [\#Executing](#Executing "wikilink"))

## A Screencast

Videos speak louder than pictures and words put together:

  - [A 5 minute quick quick tutorial on how to get started with
    swtbot](http://download.eclipse.org/technology/swtbot/docs/videos/beginners/SWTBotGettingStartedIn5Minutes)
  - [Running SWTBot tests from the command
    line](http://download.eclipse.org/technology/swtbot/docs/videos/beginners/SWTBotHeadlessTestingForNovices)

## Installing headless Testing Framework

  - If you're using PDE/Build, those bundles must be installed in your
    target-platform. If you don't use a target-platform definition, then
    it has to be installed in the Eclipse which hosts your PDE/Build
    using the following instructions.
  - If you're trying to run tests on an existing application, you'll
    need to install SWTBot stuff directly in the application (from
    installer UI or using the following instructions

### With p2 (recommanded)

From your favourite RCP application using p2, run, by replacing SWTBot
site by the SWTBot update site of the version you want to use

    SWTBOT_SITE=...
    java -jar plugins/org.eclipse.equinox.launcher_*.jar -application org.eclipse.p2.director -consolelog -repository $SWTBOT_SITE -installIU org.eclipse.swtbot.eclipse.test.junit.feature.group -installIU org.hamcrest

See [Director app wiki page](Equinox/p2/Director_application "wikilink")
for details and this [examples for installing with
Ant](http://wiki.eclipse.org/Equinox_p2_director_application/Examples/Install_into_eclipse_using_SDKProfile).

### or unzipping manually (deprecated)

This approach is deprecated because installing bundles just by unzipping
does not ensure a successful installation. Using p2 is much better as it
will generally work, and if it does not, it tells you why. Please also
note that this approach is not supported/tested since SWTBot 2.1.0.

  - Download the **Headless Testing Framework** for running tests from
    within ant. This file is called named something like
    org.eclipse.swtbot.eclipse.test-2.0.0.187-dev.zip
  - You'll need the following plugins from swtbot (you don't need all
    the swtbot packages)
      - org.eclipse.swtbot.swt.finder
      - org.eclipse.swtbot.eclipse.finder
      - org.hamcrest
      - org.junit4(recommended) you may also use org.junit
      - org.apache.log4j

## Installing your SWTBot test plugin

  - If you're using PDE/Build, then your test bundle needs to be either
    available in the workspace then built and installed at the same time
    as your other bundle, or installed in the target-platform.
  - If you're trying to run tests on an existing application, you'll
    need to install SWTBot stuff directly in the application (from
    installer UI or using the following instructions. This can be
    achieved using the p2.director
    [cammand-line](http://help.eclipse.org/indigo/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/p2_director.html)
    or [Ant
    task](http://wiki.eclipse.org/Equinox_p2_director_application/Examples/Install_into_eclipse_using_SDKProfile).

## Executing

The key is to run the
org.eclipse.swtbot.eclipse.junit.headless.swtbottestapplication

### Command-line

Here's a command line argument that's used to execute the tests:

``` bash

## Where to run the tests?
# /path/to/your/application must be replaced by the path to your application, which contains the plugins/ folder
# /path/to/your/workspace is the location of the workspace that will be used to run tests. It can be a non-existing/empty folder, so a new workspace will be created; or an existing workspace folder, which will be reused for the test execution
## Which test to run?
# com.yourcompany.test.bundle must be replaced by the Bundle-SymbolicName of the bundle which contains the test you want to run
# com.yourcompany.product.test.AllTests must be replaced by the name of the Test class you want to run
## On what application should the test run?
# com.yourcompany.product (optional) is the RCP product you want to start while running testss, If you are not using a product, please do not add the -product argument in the command below. Examples: org.eclipse.sdk, com.jboss.jbds.product...
# com.yourcompany.application is the id of the application that needs to be tested. Example: org.eclipse.ui.ide.workbench

java \
 -Xms256M -Xmx768M -XX:MaxPermSize=512M #Memory settings and other VM args such as System properties settings \
 -jar /path/to/your/application/plugins/org.eclipse.equinox.launcher_*.jar \
 -application org.eclipse.swtbot.eclipse.junit.headless.swtbottestapplication \
 -product com.yourcompany.product # optional, only if you are working with a product \
 -testApplication com.yourcompany.application \
 -data /path/to/your/workspace \
 -testPluginName com.yourcompany.test.bundle \
 formatter=org.apache.tools.ant.taskdefs.optional.junit.XMLJUnitResultFormatter,/path/to/reports/com.yourcompany.product.test.AllTests.xml \
 formatter=org.apache.tools.ant.taskdefs.optional.junit.PlainJUnitResultFormatter \
 -className com.yourcompany.product.test.AllTests \
 -os linux -ws gtk -arch x86_64 #Adapt to your os/ws/arch \
 -consoleLog -debug
```

This will run the test specified by TEST_CLASS and generate the test
output in ECLIPSE_HOME/TEST_CLASS.xml. This output can be parsed using
junitreport ant task.

### Ant

``` xml
<echo>SWTBot test</echo>
<java dir="${eclipse.home}" fork="true" output="${eclipse.test.home}/output.txt" logError="true" classname="org.eclipse.core.launcher.Main" failonerror="false">
    <classpath>
        <fileset dir="${eclipse.home}/plugins">
            <include name="org.eclipse.equinox.launcher_*.jar"/>
        </fileset>
    </classpath>
    <jvmarg line="-Xms256M -Xmx768M -XX:MaxPermSize=512M"/>
    <arg line="-application org.eclipse.swtbot.eclipse.junit.headless.swtbottestapplication"/>
    <arg line="ARGUMENTS"/>
    <arg line="FROM"/>
    <arg line="COMMAND LINE"/>
    <arg line="EXAMPLE ABOVE"/>
</java>
```

#### Pre-prepared ant tasks

The script at
<http://github.com/ketan/swtbot/blob/master/org.eclipse.swtbot.releng/test-sandbox/org.eclipse.swtbot.eclipse.finder.test.xml>
shows an example of how you can use the standard ant task available with
SWTBot:

``` xml
<ant target="swtbot-test" antfile="${library-file}" dir="${eclipse-home}">
    <property name="data-dir" value="${temp-workspace}" />
    <property name="plugin-name" value="${plugin-name}" />
    <property name="classname" value="org.eclipse.swtbot.eclipse.finder.AllTests" />
    <property name="vmargs" value=" -Xms128M -Xmx368M -XX:MaxPermSize=256M ${jvmOption}" />
</ant>
```

The ${library-file} is part of the **Headless Test Framework** and can
be viewed at
<http://github.com/ketan/swtbot/blob/master/org.eclipse.swtbot.eclipse.junit.headless/library.xml>.
This ant script performs the actual launch for the tests using the
command line above.

### Debugging from Eclipse

You can enable debug using standard JVM debug flags on your test process
*-Xdebug -Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=y*
and then using Eclipse debug "Remote Java Application", bind it to port
8000 (as specified by *socket* in command-line).

# On an already packaged RCP application

## Alter an RCP application to install and run your tests

1.  Your tests must be available in a p2 repository/update-site
2.  Use p2 UI or [p2
    director](http://help.eclipse.org/indigo/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/p2_director.html)
    in install SWTBot + your test bundles from update-sites into you
    application
3.  Use the command-line described earlier to start SWTBot test
    execution on your application (think about setting the **-product**
    and/or **-application** parameters)

You can debug this from Eclipse using the command-line arguments
described earlier.

## Or, use your IDE to run tests on an existing application

1.  Install SWTBot in your IDE to access the SWTBot configuration menus
2.  Create a Target Platform made of your application + SWTBot runtime.
3.  Import your test bundles as projects in your workspace
4.  Then use the "SWTBot tests" wizard to configure the execution: think
    about including all Target Platform + SWTBot + your tests bundles;
    and configure product to refer to your application.

You'll also be able to use Debug.

## Or, use Tycho Surefire to run tests against an existing application

Tycho is able to run JUnit tests against existing RCP applications.
Please see the following documentation to see how to configure your pom
file to allow that:
[Tycho/Testing_with_Surefire\#p2Installed_on_provisioned_RCP_application](Tycho/Testing_with_Surefire#p2Installed_on_provisioned_RCP_application "wikilink")