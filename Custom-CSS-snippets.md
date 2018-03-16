Custom CSS can change the style of the extension interface.

If the code goes wrong and you cannot access the options page, please right-click the extension icon and select "Open in new tab". In the address bar, change the `popup.html` at the end to `custom-css.html`. You can fix or reset the CSS here, as this page is not affected by the CSS.

---

Show the options in tabs instead of sections:

```css
:root[data-name=options] body {
  display: grid;
  grid-template-columns: repeat(30, auto) [fr-column] 1fr [end-column];
}
:root[data-name=options] section.active > :not(h2),
:root[data-name=options] body > :not(section) {
  grid-column: 1 / end-column;
}
:root[data-name=options] body:after {
  content: ' ';
  grid-row: 1;
  grid-column: fr-column;
  border-left: 1px solid lightgray;
  border-bottom: 1px solid lightgray;
  margin-bottom: 0.6em;
}
:root[data-name=options] section { display: contents; }
:root[data-name=options] section:not(.active) > :not(h2) { display: none; }
:root[data-name=options] section > h2 {
  grid-row: 1;
  border: 1px solid lightgray;
  border-right: 0;
  padding: 0.2em;
  margin: 0 0 0.6em 0;
  font-weight: normal;
  background-color: #eee;
  cursor: default;
}
:root[data-name=options] section.active > h2 {
  background-color: white;
  border-bottom: none;
}

```