## Simplified Syntax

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

```html
<body>
	<tab-view w:template="compo/tab-view">
		<list-view w:widget="compo/list-view" />
		<grid-view w:widget="compo/grid-view" />
	</tab-view>
</body>
```

The same result with simplified syntax, omitting `template` and `widget` operators declarations.
 
```html
<body>
	<tab-view>
		<list-view />
		<grid-view />
	</tab-view>
</body>
```
