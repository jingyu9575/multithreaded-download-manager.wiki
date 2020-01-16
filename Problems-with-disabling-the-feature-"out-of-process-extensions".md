[中文](#zh-cn)

From version 2.0, the extension can automatically detect and workaround this issue. It's suggested to reset *extensions.webextensions.remote* to default (`true`) in *about:config* to improve performance, but it is not mandatory.

<details>
<summary>Obsolete documentation</summary>
The extension currently has some problems if the Firefox feature "out of process extensions" (webext-oop) is disabled. Webext-oop is enabled by default in Windows but disabled by default in Linux/macOS, so Linux/macOS users are more affected.

The symptoms are:
1. After a download reaches 100%, the first attempt to save the file fails. The extension will use a workaround to save the file again, but the workaround requires an additional copy (conversion).
    1. This leaves the "failure" mark on the built-in download's icon.
    2. If the saving location is set to be always asked, it will show the "save as" dialog twice. If the second dialog is canceled, the file will not be saved.
2. The extension popup windows may appear blank ([Firefox Bug 1402110](https://bugzilla.mozilla.org/show_bug.cgi?id=1402110)).

If your browser is affected, you can:
* Check "The first saving attempt is problematic and I want to skip it." This option will force the workaround to be used, so the problems 1.i. and 1.ii. can be avoided. However, the additional copy is required.
* Check "Fix the problem of blank extension windows" to workaround problem 2.
* Enable webext-oop if it does not cause problems. Open `about:config`, set `extensions.webextensions.remote` to `true`.
    * macOS: Extensions fail to work when testing on Firefox 57 / macOS 10.9, so proceed with caution.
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
</details>

***
<a name="zh-cn">

### 禁用“主进程外扩展”后出现的问题

从 2.0 版本开始，扩展可以自动检测并解决这个问题。建议在 *about:config* 中将 *extensions.webextensions.remote* 重置为默认（`true`），但这不是必须的。

<details>
<summary>旧版文档</summary>

目前如果火狐的“主进程外扩展”功能被禁用，这个扩展会出现一些问题。主进程外扩展在 Windows 下默认启用，但在 Linux/macOS 下默认禁用，所以 Linux/macOS 用户受影响更严重。

现象是：
1. 下载达到 100% 后，第一次保存文件的尝试会失败。扩展会改用备用方法重试，但这个方法需要一次额外复制（转换）。
    1. 这会导致自带下载图标上显示“失败”的标记。
    2. 如果保存位置设为总是询问，“另存为”对话框会显示两次。取消第二次对话框会中断保存。
2. 扩展弹出窗口可能为空白（[Firefox Bug 1402110](https://bugzilla.mozilla.org/show_bug.cgi?id=1402110)）。

如果你的浏览器受到影响，你可以：
* 选中“第一次保存尝试有问题，我希望跳过它”。这样会始终使用备用方法，解决问题 1.i. 和 1.ii.。但额外复制无法避免。
* 选中“解决扩展窗口空白的问题”来解决问题 2.。
* 启用主进程外扩展（如果没有造成问题）。打开`about:config`，设`extensions.webextensions.remote`为`true`。
    * macOS：在 Firefox 57 / macOS 10.9 测试时扩展出错，所以请谨慎使用。
    * Linux：目前启用主进程外扩展后，[Bug 1406533](https://bugzilla.mozilla.org/show_bug.cgi?id=1406533) 导致扩展面板周围出现黑框，所以它是默认禁用的。可以使用以下 [userChrome.css](http://tieba.baidu.com/p/5435249203?pid=115305233816) 来隐藏黑框（箭头也会隐藏）：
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
</details>