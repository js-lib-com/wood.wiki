## Aggregation

```html
<ul>
	<li>...</li>
</ul>
```

```html
<div>
	<nav>...</nav>
	<ul w:compo="compo/list-control" />
</div>
```

```html
<div>
	<nav>...</nav>
	<ul>
		<li>...</li>
	</ul>
</div>
```

## Web Component

```html
<list-item>
	<img src="@image/default-icon" />
	<caption></caption>
</list-item>
```

```html
<list-control>
	<list-item>...</list-control>
</list-control>
```

```html
<list-view>
	<nav>...</nav>
	<list-control />
</list-view>
```

## Tab View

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
	<tab-view>
		<list-view />
		<grid-view />
	</tab-view>
</body>
```
