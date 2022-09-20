


- template/page/page.css
```css
body {
	width: 1000px;
}
```

- template/page/page_w1200.csss 
```css
body {
	width: 600px;
}
```

- template/page/page_w800.csss 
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

@media screen and (max-width:1200px) {
	body {
		width: 600px;
	}
}

@media screen and (max-width:800px) {
	body {
		width: 400px;
	}
}
```
