Template document contains one or more editable elements. It is an abstract document that cannot be be used by itself to generate page.

It is also known as _standalone template_ by contrast with [Inline Template](Inline-Template.md).

`res/template/page/page.htm`
```html
<body xmlns:w="js-lib.com/wood">
	<h1>Body Title</h1>
	<header w:editable="header"></header>
	<section w:editable="section"></section>
	<footer>copyright (c) 2022</footer>
</body>
```

Content is embedded into template editables. Embed element is a container for template content; it is not included into generated page.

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

## Single Editable
```html
<body xmlns:w="js-lib.com/wood">
	<h1>Body Title</h1>
	<section w:editable="section"></section>
	<footer>copyright (c) 2022</footer>
</body>
```

```html
<embed w:template="res/template/page" xmlns:w="js-lib.com/wood">
	<section w:content="section">
		<h2>Section Title</h2>
		<p>Section content...</p>
	</section>
</embed>
```

```html
<section w:template="res/template/page#section" xmlns:w="js-lib.com/wood">
	<h2>Section Title</h2>
	<p>Section content...</p>
</section>
```

## Inline Template
Inline template is referenced inside document, not its root.

```html
<article xmlns:w="js-lib.com/wood">
	<h2>Article Title</h2>
	<section w:template="res/template/section#content">
		<p>Section content...</p>
	</section>
</article>
```

template
```html
<section xmlns:w="js-lib.com/wood">
	<h2>Section Title</h2>
	<p w:editable="content"></p>
</section>
```

generated code

```
<article xmlns:w="js-lib.com/wood">
	<h2>Article Title</h2>
	<section>
		<h2>Section Title</h2>
		<p>Section content...</p>
	</section>
</article>
```
