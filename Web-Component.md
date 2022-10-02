W3C has a suite of technologies allowing to create reusable custom elements, named _Web Components_. On this suite there is an API named _Custom Elements_ that help in creating new tags with custom behavior, somewhat similar with WOOD component. See [Using Custom Elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements) from MDN.

## Custom Element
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

## Shadow DOM
