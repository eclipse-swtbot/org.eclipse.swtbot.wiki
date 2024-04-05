## Preamble

This page gives instructions in order to get started in using and
developping for the **old and deprecated** recorder. If you'd like to
use the new recorder integrated into SWTBot in early 2013, see
[SWTBot/Recorder](SWTBot/Recorder "wikilink").

## Instructions

Here are the instructions for setting up your development environment
for the recorder branch.

Follow instructions on the [SWTBot
contribution](SWTBot/Contributing "wikilink") guide to checkout and
build the source.

The source code for the recorder is located on a branch called
"recorder-spike".

1.  To run the recorder with a standalone application, start
    org.eclipse.swtbot.swt.recorder.ui.Main with the name of your
    standalone app as an argument. For example, you can use
    org.eclipse.swt.examples.controlexample.CustomControlExample as the
    argument.
2.  To run the recorder with an eclipse application, create an Eclipse
    Application launcher. Add the following code at an appropriate
    location where it will be called once.

<!-- end list -->

    Thread recorderThread = new Thread("SWTBotRecorder") {
                public void run() {
                    new SWTBotRecorderWindow().createWindow();
                }
            };

            recorderThread.start();

  - You can set -Dorg.eclipse.swtbot.recorder.actions.print=true as a VM
    argument to make the recorder print to console as it records events.

[Category:SWTBot](Category:SWTBot "wikilink")