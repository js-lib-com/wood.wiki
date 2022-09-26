Web components, as used by WOOD tools are based on W3C custom elements that allows for standard HTML elements extension and custom tag name registering. See [Using Custom Elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements) from MDN.

Usual way to declare a custom element is to use a self-executing anonymous function. By W3C convention, custom elements name should be a compound name and have at least one dash.
- lib/nav-separator.js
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

- lib/nav-separator.xml
```xml
<compo>
    <groupId>com.js-lib.web</groupId>
    <artifactId>nav-separator</artifactId>
    <version>1.0</version>
    <description>Add an empty space on 'nav' element for menu items grouping.</description>
</compo>
```

From WOOD perspective custom elements are exactly the same as the built-in ones. A custom element can be used in any WOOD component: parent or child, template or content. Anyway, need to explicitly include the script into WOOD component descriptor.

- page/index/index.xml
```xml
<page>
	<script src="lib/nav-separator.js"></script>
</page>
```

- page/index/index.htm
```html
<body>
    <nav>
        ...
        <nav-separator />
        ...
    </nav>
    ...
</div>
```
