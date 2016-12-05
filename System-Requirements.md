
## System Requirements for running UXL Launcher

To run UXL Launcher, your computer requires the following:

- [Microsoft .Net 4.6.1 Framework](https://www.microsoft.com/en-us/download/details.aspx?id=49981)

  - Ignore the ad on that page, scroll down, and click the orange Download button. May take a while to download.

- Windows versions: Windows 7 SP1, 8.1, 10.
  - Windows 8.0 is untested although it might work.

- Architectures: x86 (32-bit) and x64 (64-bit.)

- Hardware requirements: At least a 1.2 GHz CPU; 1 GB of RAM or more.

- Disk space:

  - 32-bit: 3 GB space free.
  - 64-bit: 3 GB space free.

- To properly view the License and Acknowledgements in the About window, you'll need Internet Explorer.

- Note that you might have problems with running this on corporate computers. The ClickOnce security settings are disabled in UXL Launcher due to Visual Studio building problems.
<br>
<br>
<br>
## System Requirements to build UXL Launcher from source

In addition to the requirements for simply running UXL Launcher, your computer requires the following software to build it from source code:

- [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159)
- [Windows PowerShell 5.0](https://www.microsoft.com/en-us/download/details.aspx?id=50395)

If you would like to automatically build UXL Launcher from source, you can use my [UXL Autobuild Script](https://gist.github.com/DrewNaylor/22e3f1cded702fff494a46dabe643fde) (AKA UAS) Batch script to automatically download, build, and run the latest, bleeding-edge changes from the master branch. Do note, however, UAS isn't recommended for people who want stable software due to the fact that things may break at any time.

If you don't want to use a script to build UXL Launcher, here's how to do it manually:

1. First, clone the Git repository by running: <code>git clone https://github.com/DrewNaylor/UXL-Launcher.git</code> or [download the Zip file for the master branch](https://github.com/DrewNaylor/UXL-Launcher/archive/master.zip).

2. Next, open your command prompt and drag the <code>MSBuild.exe</code> file into the prompt. You can also create a shortcut to <code>MSBuild.exe</code> and place it on your desktop for easy access.

3. Third, after dragging <code>MSBuild.exe</code> into the Command Prompt, navigate to where you placed the source code for this project and find the <code>VBProj</code> file. It should be under <code>MSOfficeAppLauncher64-master\MSOfficeAppLauncher\MSOfficeAppLauncher64.vbproj</code>. Note that the filename and location may differ slightly based on which "Edition" of the app launcher code you download.

4. Fourth, insert a space after the <code>MSBuild.exe</code> line inside your Command Prompt, then drag that <code>VBProj</code> file we found earlier into the Command Prompt.

5. And finally, press the <code>Enter</code> or <code>Return</code> key on your keyboard to build the project! After it's complete, you'll find your compiled files in <code>MSOfficeAppLauncher\bin\Debug</code>. Simply double-click the file that says <code>MSOfficeAppLauncher64.exe</code> found within that folder and it will run. If you have trouble, please create a GitHub Issue pertaining to what you're having trouble with and either myself or someone else will assist when they get the chance.