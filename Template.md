`res/template/page/page.htm`
```html
<body xmlns:w="js-lib.com/wood">
	<h1>Body Title</h1>
	<header w:editable="header"></header>
	<section w:editable="section"></section>
</body>
```

Content is embedded into template editables.

`res/page/home/home.htm`
```html
<embed w:template="res/template/page" xmlns:w="js-lib.com/wood">
	<header w:content="header">
		<h2>Header Title</h2>
		<p>Header content...</p>
	</header>

	<section w:content="section">
		<h2>Section Title</h2>
		<p>Section content...</p>
	</section>
</embed>
```
