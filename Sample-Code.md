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

```html
<body>
	<tab-view w:template="compo/tab-view">
		<list-view w:compo="compo/list-view" />
		<grid-view w:compo="compo/grid-view" />
	</tab-view>
</body>
```

## Grid Layout

```html
<body>
	<grid-layout columns="1fr 30vw" rows="48px 1fr">
		<grid-cell row="1" column="1/3">
			<nav>...</nav>		
		</grid-cell>
		<grid-cell row="2" column="1">
			<geo-map />
		</grid-cell>
		<grid-cell row="2" column="2">
			<tab-view />
		</grid-cell>
	</grid-layout>
</body>
```
