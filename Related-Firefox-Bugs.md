### Features

[1344648](https://bugzilla.mozilla.org/show_bug.cgi?id=1344648): Allow extensions to integrate into the built-in download dialog.

[1255507](https://bugzilla.mozilla.org/show_bug.cgi?id=1255507): Provide built-in download information from previous sessions, so the downloaded file can still be opened or deleted after Firefox restart.

[1342563](https://bugzilla.mozilla.org/show_bug.cgi?id=1342563): Allow extensions to save files in a specified folder, outside of the default downloads folder.

[1457500](https://bugzilla.mozilla.org/show_bug.cgi?id=1457500): Support content handlers in extensions. This may or may not solve the [issue #27](https://github.com/jingyu9575/multithreaded-download-manager/issues/27).

### Bugs

~~[webext-oop](https://bugzilla.mozilla.org/show_bug.cgi?id=webext-oop): The "out of process extensions" feature, currently enabled in Windows but disabled by default in Linux/macOS. Without this feature, this extension has some [[performance and behavior problems|Problems with disabling the feature "out of process extensions"]].~~

~~* [1406533](https://bugzilla.mozilla.org/show_bug.cgi?id=1406533): Fix black borders around extension panels with webext-oop enabled in Linux. This is the last blocker of webext-oop on Linux.~~

[1271047](https://bugzilla.mozilla.org/show_bug.cgi?id=1271047): Open extension dialogs at specified position. The extension can fix the position afterwards, but it causes flashing.

### Unwanted Changes

[1254928](https://bugzilla.mozilla.org/show_bug.cgi?id=1254928): This will remove a non-standard feature (IDBMutableFile) that this extension relies on. I do not know any alternative with reasonable performance.
