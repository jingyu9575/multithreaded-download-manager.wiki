Firefox does not allow extensions to modify the built-in download window. If automatic prompt is enabled in this extension, the user has to click *continue in browser* to access the built-in *open* and *save* actions.

However, it is possible to add these actions to the extension prompt dialog with a workaround. This has only been tested on Windows currently. This workaround changes the file type to a unique value, and sends it to the built-in download manager. It has an option to remember the action for a specific file type. If the *open* or *save* action is remembered, the extension can use it for subsequent downloads by changing to the same file type.

It is unknown whether this is a bug or an intented feature of Firefox. 

![screenshot](https://user-images.githubusercontent.com/8923139/71245253-9d15ef80-2314-11ea-8097-82255c61f9a6.png)

## Configuration

Enable the "show quick actions for built-in download in automatic prompt" option in the *advanced* options page. 

Click the *configure "open"* link. Choose the *open with* action, and browse to a program that can open all types of files. On Windows, the Windows Explorer program can be used (typically at `C:\Windows\System32\explorer.exe`). Check *do this automatically for files like this from now on*.

Click the *configure "save"* link. Choose the *save file* action and remember it instead.

## Issues after reinstallation

If the extension has been uninstalled and reinstalled, this feature may stop working even if it appears to be configured successfully. In this case, the settings need to be reset in Firefox Options. Find all MDM-OPEN and MDM-SAVE file types in the *applications* section of the *general* page, and reset the values to *always ask*. Then configure the feature again in the extension options.


