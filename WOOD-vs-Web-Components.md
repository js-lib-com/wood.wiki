Both uses JavaScript to define a custom element.

```javascript
(function () {
    class NavSeparator extends HTMLElement {
        constructor() {
            super();
        }
    }

    customElements.define("nav-separator", NavSeparator);
})();
```

Key difference is: web component uses JavaScript to define HTML layout and related CSS styles whereas WOOD component follows separation of concern and uses separated files. So four files per WOOD component instead a single one.

Major web component advantage is that it can be embedded into any HTML file; need only to include the script into page. Anyway, is acceptable for web component to use external style file and media resources in which case they should be included too.
