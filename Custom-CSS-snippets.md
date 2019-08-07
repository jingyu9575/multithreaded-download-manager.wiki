Custom CSS can change the style of the extension interface.

If the code goes wrong and you cannot access the options page, please right-click the extension icon and select "Open in new tab". In the address bar, change the `panel/panel.html` at the end to `options/custom-css.html`. You can fix or reset the CSS here, as this page is not affected by the CSS.

---



#### Custom Theme by @farshad991

![Screenshot](https://user-images.githubusercontent.com/8923139/62596337-77172200-b914-11e9-8265-54b4efad0218.png)

```css
body:not(section) {
	background-color: #F5F6F7;
}

.progress-canvas {
	background-color: #D5D2C1;
	filter: brightness(1.1) contrast(0.9);
	border: 1px solid #A3A08F;
	border-radius: 3px;
}

.task {
	border-bottom: 2px solid #E3E4E6;
}

.summary-row {
	margin-bottom: 4px;
}

.summary-row>button {
	background-color: #E5E5E5;
	padding: 2px 5px 2px 5px;
	border-top: 1px solid #E3E4E6;
	border-bottom: 1px solid #E3E4E6;
}

.summary-row>button:not([disabled]):hover {
	background-color: #D7D7D7;
}

#toolbar {
	background-color: #E3E4E6;
}

#toolbar>button {
	background-color: #E3E4E6;
}
```