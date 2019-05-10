The extension requires access to the internal storage (indexedDB). ~~In Firefox 58 or earlier,~~ If the "always use private browsing" mode is on or "accept cookies from websites" is off, Firefox prevents extensions from using indexedDB, and the extension will not work. ~~Firefox 59 will [fix this](https://bugzilla.mozilla.org/show_bug.cgi?id=1406675).~~ Although it is claimed to be fixed in Firefox 59, the problem still happen sometimes on the latest Firefox version.

If your browser is affected, you can customize the settings and create an exception for this extension:


Settings → Privacy and Security → History

Change "Firefox will..." to "Use custom settings for history".

Disable "Always use private browsing mode". Uncheck "Remember ... history" if you want, and there is [not much difference](https://support.mozilla.org/en-US/questions/1195594) between these options and "Always use private browsing mode".
![image](https://user-images.githubusercontent.com/8923139/35153723-0f117ab8-fd6b-11e7-9977-11d1926c38b1.png)

In another tab, open `about:debugging#addons`, find this extension, right click "Manifest URL", and copy the link.
![image](https://user-images.githubusercontent.com/8923139/35153804-55a7d12a-fd6b-11e7-9d54-b8ace4894671.png)

Then return to the settings tab, click the "Exceptions" button after "Accept cookies from websites" (the checkbox does not need to be checked), paste the link into the exception dialog, and click "Allow", "Save changes".
![image](https://user-images.githubusercontent.com/8923139/35154034-01c0d2fe-fd6c-11e7-8b14-6c2364dc3f1c.png)

Restart.
