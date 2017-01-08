These changelogs are from older versions of Drew's App Launcher before it was called UXL Launcher. I copied them from the Drew's App Launcher wiki for the most part.

## This area contains the old changelogs from the 32-bit version of my app launcher.
All text is the same as the original text except for some formatting and fixing stuff Markdown doesn't like.

### 32-Bit Version History Window (before I used an HTML RSS feed.)

~~~~~~~~~~~~~~~~~~~~~~~~~~
32-Bit Edition:



VERSION 2.5


V. 2.5 Update 0: Added seperate "Version History" windows for both
	32-bit and 64-bit editions for times that updates cover only
	one edition.

____________

VERSION 2.4


V. 2.4 Update 3.1: Minor bug fixes. Added the "Version History" 
	pane for 32-bit.

V. 2.4 Update 2:   Added a few new features (not sure if it was both editions 
	or what.)

__________________

EARLY VERSIONS


V. 1.1.0.1: First version of this program that happened to be 32-bit.
~~~~~~~~~~~~~~~~~~~~~~~~~~


--

### 32-Bit Version History Column (the column which is deprecated on the About tab.)

~~~~~~~~~~~~~~~~~~~~~~~~~~
What's New


Version 2.5
----------------------------------------
Update 0: Getting ready to add some
	"secret" features

Version 2.4
----------------------------------------

32-Bit and 64-Bit Editions:
===============

Update 3.1 Minor bug fixes.

Update 3 changed the shortcut on my About page to work.

Update 2 added some new features.

64-Bit Edition:
===============

Update 3 changed some text in the About page.
Update 3 also added this column.
~~~~~~~~~~~~~~~~~~~~~~~~~~

---

## This page contains an old changelog from the 64-bit version of my app launcher.
All text is the same as the original text except for some formatting and fixing stuff Markdown doesn't like.

### 64-Bit Version History Column (the column which is deprecated on the About tab.)

~~~~~~~~~~~~~~~~~~~~~~~~~~
What's New


Version 2.5
----------------------------------------
Update 1: First version for 64-bit and 
	32-bit to have non-
	copyrighted icons. 
	Some other improvements
	and bug fixes as well.

Update 0: Getting ready to add some
	"secret" features

Version 2.4
----------------------------------------

32-Bit and 64-Bit Editions:
===============

Update 3.1 Minor bug fixes.

Update 3: Website link on About page now works.

Update 2 added some new features.

64-Bit Edition:
===============

Update 3 changed some text in the About page.
Update 3 also added this column.
~~~~~~~~~~~~~~~~~~~~~~~~~~

---

# Below are the changelogs from the Releases page.

--

## Drew's App Launcher version 2.6.1 32-bit:

This is the first version to:

- Be licensed under the Gnu GPL v3+ and Drew's Modification Exception, officially.
- Return to the "X.Y.Z" version numbering after I started the "X.Y. Update Z" system.
- Released after being uploaded to GitHub.
- Released as a public release. 

I recommend that you read the old changelogs in the Wiki.
Be sure to read the Readme file in the archive, too.

--

## Drew's App Launcher version 2.7 32-bit:

Just like with the 64-bit version, the new 2.7 release for my app launcher is here!

Below this text are the Zip file to extract and the source code! I will update this box with the changelog when I get that done. I will also create an installer in a few days.

There's a README file in the archive, so be sure to read it.

EDIT 3/3/2016: Alright. I got the changelog done. Here it is. I hope you like long changelogs!

Added:

++ Options window: User can now decide whether to view the changelog feed in the default browser or
using the old integrated page. This option is in the form of a checkbox and is automatically checked
by default. If this checkbox is unchecked, the "Version History" buttons on the About page will open a
small window with a WebBrowser control pointing to 
"C:\resources.drew_general\rss_feeds\drews-apps_office32launch-rss.html," or whatever the relevant file
is for that button. If the checkbox is checked, however, the buttons will simply point the
default browser to the RSS feed directly. The text for the checkbox changes depending on if
the checkbox is checked or not.

++ Options window: Added a "Clear" button to clear the Office Drive Location textbox.

++ Code changes: Added a "Region" around the Office application launcher code section to tuck it away
when modification isn't required.

++ Probably introduced a few bugs.


Modified or Changed:

// Options window: Moved portions of the UI down and resized the window to accommodate
the new changelog feed style thing option.

// Options window: Resized the bottom of the Office Drive Location groupbox up to reduce wasted space.

// Options window: Anchored the buttons at the bottom so that I don't have to try to make them perfectly
aligned with the bottom of the window when I resize it.

// Options window: A panel is now 2 pixels wider. Or taller.

// Options window: The buttons at the bottom of the window are slimmer to 
match the text on the button. Please let me know if this causes any problems.

// About tab: Updated the version number (obviously.)

// Code changes: Updated the changelog display code (Version History buttons on About tab) to accommodate
the new "changelog presentation" option.

// Code changes: Updated some code comments, such as "'Save the settings for the "Drive Selector" textbox
and other settings if I implement them," is now "'This is where to look up the drive for launching the
programs." The reason for this comment being changed in particular is because I put in a section for the 
changelog checkbox display thing option and it has its own code comment in the My.Settings section.


Removed:

-- Code changes: Removed every instance of "System.Diagnostics" from the code because it seems
like it could be a security risk, besides the fact that it doesn't seem to help with opening my 
websites. If I still have any "System.Diagnostics" in my code, please let me know.

-- Code changes: Removed excess code for the TextBox1_TextChanged event in the OptionsWindow32.vb file.
There was literally no actual code in that block.


Deprecated:

!! Support will be removed for the old internal changelog pages BY VERSION 3.0. Version 3.0 is planned
to be a stable version, and will not support the HTML RSS feed files. However, the "Version History"
buttons in the About tab will go straight to the feed on my website in the default browser.

!! Even though this is only stated in the application itself, the "Version History" textbox on the right
side of the About tab (not the "Version History" buttons which go to the RSS feed) will be removed in the
future, probably by the time version 3.0 is released. If you miss that column, don't worry because I
put all the old version history text on the Wiki on my GitHub repositories for the App Launcher. By
version 2.9 the textbox should state something along the lines of "This textbox will be removed by
version 3.0. If you would like to read the old changelogs for this application, please visit the Wiki
at <wiki address.>" If you look at that textbox in the application, you'll already notice that I don't
care about it at all, especially the formatting.

--

## Drew's App Launcher 2.8 (Snapshot Preview 1) 32-bit:

Quick note about the "Snapshot Previews;" they're prerelease versions of a future version of the software and don't represent the final release at all. They may be buggy or not have features that you expected would be in the final version. But that's OK if you just want to check out a binary release of where the code currently is instead of building it yourself!

Now that I got that out of the way, today (Saturday, May 21, 2016) I'm releasing a Snapshot Preview of version 2.8 of my app launcher! At the bottom of this page you will find Zip/Tar.Gz files with the source code as well as a Zip file (MSOAppLauncher32-Ver2.8-Preview1.zip) with the binary files precompiled! I recommend that you read the README file included in the archive for information on running the app launcher. Note that the source is available in the archive with the binaries.

Here's the changelog!

---

Added:

++ Options window: When the user clicks the "Clear" button to clear the textbox for typing in the drive location for Microsoft Office, the textbox is now selected automatically after it's cleared. Typing in a capital letter is still required.

--

Modified or Changed:

// Changed the License file a bit to make it look less confusing. I didn't touch the GPL at all; I only modified my Modification Exception and the text at the top of the document.

// The LICENSE file has been renamed to LICENSE.txt in the archive with the binaries so that people can read it easier on Windows-based devices.

// Updated copyright years from 2013-2015 to 2013-2016.

// Options window: If the user types in unacceptable characters into the textbox for drive location, the messagebox now mentions the "Clear" button.

// I changed the text of the "More Applications..." link to "Drew's GitHub Profile..." Now it takes the user to my GitHub profile instead of my drews-apps.weebly.com website. I also changed the text of the "Main Website..." link to "Drew's Main Website."

// I changed the support URL to the Issues page in this GitHub repo instead of my drews-apps.weebly.com website.

// I changed the size of some of the groupboxes and textboxes in the About tab.

// Changed the "Next" text in the titlebar to "Snapshot Preview." Also changed the sentence in the "Notes" groupbox that talks about the "Next" text in the titlebar to one that informs the user that the software they're currently using is prerelease.

// The "Version History" buttons on the About tab now take the user to my GitHub Releases feed instead of the drews-apps.weebly.com feed.

--

Removed:

-- I have disabled the Visual Studio hosting process for debugging because it was complaining about not having permission to delete the EXE files in the bin folder. As a result, I have also disabled the ClickOnce security settings.

-- Removed another instance of "System.Diagnostics," this time in the 'WaitForRSSChangelog.vb" file.

-- Deleted an extra Solution file that wasn't really doing anything.

--

## Internal Changelog Pages (internalpgs-2):

I made this release so that people could know to visit my GitHub profile just in case bloople.net ever goes down. Download the file titled "internal-changelog-pages.zip" below this text. After the 1.5 KB download is finished, extract the archive and follow the instructions in the included text file titled "where-to-find-internalpgs.txt." Note that this release does not contain a newer version of my app launcher although you can download the current source on Master below and build it yourself if you like. It's not stable yet, though.