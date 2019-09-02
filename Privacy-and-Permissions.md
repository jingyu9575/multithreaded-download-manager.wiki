[中文](#zh-cn)

This extension does not collect or upload your data. It has no home server or analytics. The only network connections are for download tasks.

If the "enable specific behaviors for certain websites" option is enabled, the extension may request the description page from the same website of the download (e.g. https://drive.google.com/file/d/.../view for Google Drive files), to get the file name, size, or other metadata. 

Required extension permissions:

| Permission | Usage |
| --- | --- |
| Access your data for all websites | <ul><li>To make connections and download files from all web sites.</li><li>To find the links and images from websites for batch downloads.</li></ul> |
| Get data from the clipboard | When creating a new task from the panel's toolbar, the URL in the clipboard is pasted as the default URL. |
| Input data to the clipboard<br>(added in v2) | <ul><li>To detect a [Firefox bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1272869). Firefox has several issues when "out of process extensions" is disabled, including this one, so the extension checks this and decides whether workarounds are needed.</li><li>It also makes the "copy download link" buttons easier to implement, but it is not strictly required.</li></ul>The clipboard will not be modified without clicking the copy buttons. |
| Download files and read and modify the browser’s download history | <ul><li>After the whole file has been downloaded, the file is saved via the built-in download manager. </li><li>When a task is removed, the corresponding item in the built-in download manager is deleted.</li></ul> |
| Open files downloaded to your computer | To open the file when double-clicking the completed task, or clicking the "open file" icon. | 
| Display notifications to you | For the option "show a notification when all downloads are completed". | 
| Access browser tabs | <ul><li>When the option "show the options page in a dedicated tab" is enabled, the options page gets the current tab's URL to decide if it is opened inside the addon manager and needs to move out. </li><li>When downloading a link from a web page, the tab's URL is loaded as the referrer. </li></ul> |
| Store unlimited amount of client-side data | The requested files are first downloaded to the internal storage. This permission makes the extension's internal storage unlimited in size and not automatically cleaned. |


***
<a name="zh-cn">

这个扩展不会收集或上传你的信息，不会连接你没有指定的服务器，也不会“分析”你的活动。唯一的网络连接就是下载任务。

如果“启用特定网站的特殊行为”选项被启用，扩展可能会访问同一网站上的下载信息页面（例如下载 Google Drive 文件时访问 https://drive.google.com/file/d/.../view ），来获取文件名、大小或其他信息。

扩展需要以下权限工作：

| 权限 | 用途 |
| --- | --- |
| 存取您在所有网站的数据 | <ul><li>可向所有网站建立网络连接，下载文件。</li><li>查找网页上的链接和图片，用于批量下载。</li></ul> |
| 获取剪贴板数据 | 点击工具栏的新建任务按钮时，剪贴板中的网址会自动粘贴。 |
| 输入数据到剪贴板<br>(版本 v2 新增) | <ul><li>检测火狐的一个[问题](https://bugzilla.mozilla.org/show_bug.cgi?id=1272869)。如果禁用了“主进程外扩展”功能，火狐会出现很多问题（包括这个），因此扩展检测它来确定是否要对这些问题应用修复。</li><li>此权限简化了“复制链接”等按钮的代码，但并不是必需的。</li></ul>除非点击复制按钮，扩展不会修改剪贴板。 |
| 下载文件和读取与修改浏览器的下载历史 | <ul><li>文件全部下载完成后，扩展调用内置下载保存它。</li><li>删除任务时删除对应的内置下载项目。</li></ul> |
| 打开已下载至您的计算机的文件 | 在已完成任务上双击或点击“打开文件”按钮，可以打开下载的文件。 | 
| 为您显示通知 | 用于“全部下载完成时显示通知”选项。 | 
| 存取浏览器标签页 | <ul><li>如果选中了“在单独的标签页中显示扩展选项”，扩展选项页面会检查所在的网址，当在附加组件管理器中打开时自动移动出来。</li><li>下载网页上的链接时，读取当前页的网址作为引用页。 </li></ul> |
| 无限量存储客户端数据 | 下载的文件会先保存到火狐的内部存储。这个权限解除了内部存储的大小限制，并防止自动清除。|
