Web components, as used by WOOD tools are based on W3C custom elements that allows for standard HTML elements extension and custom tag name registering. See [Using Custom Elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements) from MDN.

Usual way to declare a custom element is to use a self-executing anonymous function. By W3C convention, custom elements name should be a compound name and have at least one dash.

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

```xml
<compo>
    <groupId>com.js-lib.web</groupId>
    <artifactId>nav-separator</artifactId>
    <version>1.0</version>
    <description>Add an empty space on 'nav' element for menu items grouping.</description>
</compo>
```

This way is enough to include the script and newly defined custom tag name is ready to use.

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

## Shorthand Syntax

```html
<tab-view></tab-view>
```

```html
<list-view>
</list-view>
```

```html
<grid-view>
</grid-view>
```

Canonical syntax to declare tab view and its children.

```html
<body>
	<tab-view w:template="compo/tab-view">
		<list-view w:compo="compo/list-view" />
		<grid-view w:compo="compo/grid-view" />
	</tab-view>
</body>
```

The same result with simplified syntax, omitting `template` and `compo` operators declaration.
 
```html
<body>
	<tab-view>
		<list-view />
		<grid-view />
	</tab-view>
</body>
```
