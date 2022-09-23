
## Media Queries

```xml
<project>
	...
	<media-queries>
		<media-query alias="portrait" expression="orientation: portrait" />
		<media-query alias="lgd" expression="min-width: 1200px" />
		<media-query alias="mdd" expression="max-width: 992px" />
		<media-query alias="smd" expression="max-width: 768px" />
		<media-query alias="xsd" expression="max-width: 560px" />
		<media-query alias="h700" expression="max-height: 700px" />
	</media-queries>
	...
</project>
```

## Styles Processing

- template/page/page.css
```css
body {
	width: 1000px;
}
```

- template/page/page_logd.csss 
```css
body {
	width: 600px;
}
```

- template/page/page_smd.csss 
```css 
body {
	width: 400px;
}
```

Result CSS file:

```css
body {
	width: 1000px;
}

@media screen and (min-width:1200px) {
	body {
		width: 600px;
	}
}

@media screen and (max-width:768px) {
	body {
		width: 400px;
	}
}
```
