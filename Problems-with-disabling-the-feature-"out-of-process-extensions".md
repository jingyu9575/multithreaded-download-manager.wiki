The extension currently has some problems if the Firefox feature "out of process extensions" (webext-oop) is disabled. Webext-oop is enabled by default in Windows but disabled by default in Linux/macOS, so Linux/macOS users are more affected.

The symptoms are:
1. After a download reaches 100%, the first attempt to save the file fails. The extension will use a workaround to save the file again, but the workaround requires an additional copy (conversion).
    1. This leaves the "failure" mark on the built-in download's icon.
    2. If the saving location is set to be always asked, it will show the "save as" dialog twice. If the second dialog is canceled, the file will not be saved.
2. The extension popup windows may appear blank ([Firefox Bug 1402110](https://bugzilla.mozilla.org/show_bug.cgi?id=1402110)).

If your browser is affected, you can:
* Check "The first saving attempt is problematic and I want to skip it." This option will force the workaround to be used, so the problems 1.i. and 1.ii. can be avoided. However, the additional copy is required.
* Enable webext-oop if it does not cause problems. Open `about:config`, set `extensions.webextensions.remote` to `true`.
    * macOS: Extensions fail to work when testing on Firefox 57 / macOS 10.9, so proceed with caution, or use the workaround option.
    * Linux: Currently [Bug 1406533](https://bugzilla.mozilla.org/show_bug.cgi?id=1406533) causes black borders around extension panels if it is enabled, so it is disabled by default. You can use the following code in [userChrome.css](https://www.reddit.com/r/FirefoxCSS/comments/73dvty/tutorial_how_to_create_and_livedebug_userchromecss/?ref=share&ref_source=link) to hide it (the arrow is also hidden):
```css
	#widget-overflow[remote=true],
	#customizationui-widget-panel[remote=true],
	.browser-extension-panel[remote=true] {
		margin-top: 4px !important;
		margin-right: -16px !important;
	}
	#widget-overflow[remote=true] .panel-arrowbox,
	#customizationui-widget-panel[remote=true] .panel-arrowbox,
	.browser-extension-panel[remote=true] .panel-arrowbox {
		display: none !important;
	}
	#widget-overflow[remote=true] .panel-arrowcontent,
	#customizationui-widget-panel[remote=true] .panel-arrowcontent,
	.browser-extension-panel[remote=true] .panel-arrowcontent {
		margin: 0 !important;
	}
```
    