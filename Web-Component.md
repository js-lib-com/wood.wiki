Web components, as used by WOOD tools are based on W3C custom elements that allows for standard HTML elements extension and custom tag name registering. 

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
