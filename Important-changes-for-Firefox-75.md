Firefox 75 has removed an important functionality (`IDBMutableFile`) used by the extension. From version 3.2, the extension is forced to use another storage method to be compatible. The caveats are:

* **You will need to pause all tasks before exiting the browser.** Otherwise, some progress will be lost depending on the extension parameters.
* Existing downloads using the old method cannot be continued with the new method. **If you are currently downloading a large file, it is suggested to wait for it to complete before upgrading Firefox.**
* Performance drops have not been noticed during tests, but they may vary with different system conditions and parameters.

This new storage method was first introduced in version 3.0 as an option. If you have set the *storage API* option to *Segmented files*, you can reset it to *default* in 3.2.

---

火狐 75 移除了扩展使用的一项重要功能（`IDBMutableFile`）。从版本 3.2 开始，扩展改用另一个存储方法来解决兼容问题。请注意：

* **现在退出浏览器前必须手动暂停所有下载项目。** 否则，根据扩展参数设定，可能丢失部分进度。
* 使用旧方法下载的文件无法用新方法继续。**如果正在下载较大文件，建议等待下载完成后再更新火狐。**
* 新方法测试时没有观察到性能问题。但是，不同的系统条件和扩展参数可能导致性能下降。

这个新方法已在版本 3.0 作为一个选项提供。如果已将“存储 API”设为“分段文件”，现在可以在 3.2 中改回“默认”。