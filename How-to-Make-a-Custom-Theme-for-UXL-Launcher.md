Please note that this page isn't ready yet and it was created just to have a link in the Version 3.1 Release Candidate 1 changelog ready for people to click on for when it is ready.

This page will include info on turning on debug labels (to have an easy way to preview the theme file as it's saved), configuring the custom theme file to use to be the one the theme designer wants, what must be included in a custom theme, things that can be changed with a custom theme, and information on how the `UseThemeEngineVersion` XML element works in the theme engine itself.

UXL Launcher Theme Engine is currently at version 1.01.

## Supported file extensions

Although the primary file extension for UXL Launcher themes is XML, regular text files are also officially supported. Other file extensions, such as JS (JavaScript) or VB (Visual Basic) may work, though it's not recommended.

## Making a custom theme

At a minimum, all UXL Launcher themes must have at least the opening and closing root XML elements (tags) as shown below:

```xml
<UXL_Launcher_Theme>

</UXL_Launcher_Theme>
```