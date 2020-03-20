Custom CSS can change the style of the extension interface.

If the code goes wrong and you cannot access the options page, please right-click the extension icon and select "Open in new tab". In the address bar, change the `panel/panel.html` at the end to `options/custom-css.html`. You can fix or reset the CSS here, as this page is not affected by the CSS.

---



#### Custom Themes by @farshad991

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

---

<img src="https://user-images.githubusercontent.com/8923139/63171021-400be380-c06d-11e9-8c4b-b09b2b12a51a.png" width="500">

```css
body:not(section) {
	background-color: #F5F6F7;
}

.summary-row>button:active,
.summary-row>button:focus,
#toolbar>button:active,
#toolbar>button:focus {
	outline: none !important;
}

.progress-canvas {
	background-color: #D5D2C1;
	filter: brightness(1.1) contrast(0.9);
	border: 1px solid #A3A08F;
	border-radius: 3px;
}

.task {
	color: #2F2F2F;
	padding: 10px 8px;
	border-bottom: 2px solid #E3E4E6;
}

.task:hover {
	background-color: #EDEDED;
}

.summary-row {
	margin-bottom: 4px;
}

.summary-row>button {
	color: #525252;
	padding: 4px;
	margin-left: 2px;
	border-radius: 3px;
}

.summary-row>button:not([disabled]):hover {
	background-color: #4285F4;
}

#toolbar {
	background-color: #E3E4E6;
}

#toolbar>button {
	color: #525252;
	background-color: #E3E4E6;
}

button.task-action:hover {
	color: #FFFFFF;
}

button.task-action:last-child:hover {
	background-color: #EA4949;
	color: #FFFFFF;
}
```

---

<img src="https://user-images.githubusercontent.com/8923139/63171247-b9a3d180-c06d-11e9-9bf9-e166713486c7.png" width="500">

Requires dark theme.

```css
body:not(section) {
	background-color: #4A4A4F;
}

.summary-row>button:active,
.summary-row>button:focus,
#toolbar>button:active,
#toolbar>button:focus {
	outline: none !important;
}

.progress-canvas {
	background-color: #323234;
	border: 1px solid #5A5A5C;
	border-radius: 3px;
}

.task {
	color: #CACACA;
	padding: 10px 8px;
	border-bottom: 2px solid #5A5A5C;
}

.task:hover {
	background-color: #535358;
}

.summary-row {
	margin-bottom: 4px;
}

.summary-row>button {
	color: #404040;
	padding: 4px;
	margin-left: 2px;
	border-radius: 3px;
}

.summary-row>button:not([disabled]):hover {
	color: #000000;
	background-color: #4285F4;
}

#toolbar {
	background-color: #323234;
}

#toolbar>button {
	color: #323234;
	background-color: #323234;
}

button.task-action:hover {
	color: #FFFFFF;
}

button.task-action:last-child:hover {
	background-color: #F44242;
	color: #000000;
}

.task-form {
	background-color: #4A4A4F;
	color: #D8D8D8;
}

input,
button {
	background-color: #3A3A3A;
	border: 1px solid #323232;
	color: #D8D8D8;
}

button:hover {
	background-color: #494949;
}
```

---

<img src="https://user-images.githubusercontent.com/8923139/77171737-2f1cc800-6abd-11ea-8b07-677c2066067c.png" width="500">

```css
body:not(section) {
	background-color: #EDF5FC;
}

.task:hover {
	background-color: #F7FAFC;
}

.summary-row>button:active,
.summary-row>button:focus,
#toolbar>button:active,
#toolbar>button:focus {
	outline: none !important;
}

.task {
	color: #2F2F2F;
	padding: 10px 8px;
	border-bottom: 2px solid #CEDFF2;
}

.task:last-child {
	border-bottom: 0px;
}

.progress-canvas {
	background-color: #DBDAD5;
	filter: brightness(1.1) contrast(0.9);
	border: 1px solid #A3A08F;
	border-radius: 3px;
}

.summary-row {
	margin-bottom: 4px;
}

.summary-row>button {
	color: #4285F4;
	padding: 3px;
	margin-left: 3px;
	border-radius: 2px;
}

button.task-action:hover {
	color: #FFFFFF;
}

.summary-row>button:not([disabled]):hover {
	background-color: #FF9245;
}

button.task-action:last-child {
	color: #FF9245;	
}

button.task-action:last-child:hover {
	color: #FFFFFF;
	background-color: #FE4A45;
}

#toolbar {
	background: rgb(15, 96, 204);
	background: linear-gradient(0deg, rgba(15, 96, 204, 1) 0%, rgba(32, 115, 220, 1) 50%, rgba(66, 137, 225, 1) 100%);
}

#toolbar>button {
	color: #EBEBEB;
}

#toolbar>button[disabled] {
	color: #B3B3BE;
}

.average-speed {
	color: #9E722B;
	font-weight: bold;
}
```

---

<img src="https://user-images.githubusercontent.com/8923139/77172027-9c305d80-6abd-11ea-9cc2-84c2e6cdaa38.png" width="500">

```css
body:not(section) {
	background-color: #EDF5FC;
}

.task:hover {
	background-color: #F7FAFC;
}

.summary-row>button:active,
.summary-row>button:focus,
#toolbar>button:active,
#toolbar>button:focus {
	outline: none !important;
}

.task {
	color: #2F2F2F;
	padding: 10px 8px;
	border-bottom: 2px solid #CEDFF2;
}

.task:last-child {
	border-bottom: 0px;
}

.progress-canvas {
	background-color: #DBDAD5;
	filter: brightness(1.1) contrast(0.9);
	border: 1px solid #A3A08F;
	border-radius: 3px;
}

.summary-row {
	margin-bottom: 4px;
}

.summary-row>button {
	color: #FFFFFF;
	padding: 3px;
	margin-left: 3px;
	border-radius: 2px;
	background-color: #4C8DF5;
}

button.task-action:hover {
	color: #FFFFFF;
}

.summary-row>button:not([disabled]):hover {
	background-color: #268C2E;
}

button.task-action:last-child {
	background-color: #FF9245;
}

button.task-action:last-child:hover {
	background-color: #FE4A45;
}

#toolbar {
	background: rgb(15, 96, 204);
	background: linear-gradient(0deg, rgba(15, 96, 204, 1) 0%, rgba(32, 115, 220, 1) 50%, rgba(66, 137, 225, 1) 100%);
}

#toolbar>button {
	color: #EBEBEB;
}

#toolbar>button[disabled] {
	color: #B3B3BE;
}

.average-speed {
	color: #9E722B;
	font-weight: bold;
}
```