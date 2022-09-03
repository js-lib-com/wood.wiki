It is allowed to aggregate a component that on its turn implements a template, in which case we have three files: aggregating page where component is included, component itself and component template.

![](images/inline-template-explicit.svg)

Related files content.

page.htm
```html
<body xmlns:w="js-lib.com/wood">
	<h1>Page Title</h1>
	<article w:compo="component"></article>
</body>
```

component.htm
```html
<section w:template="template#section" xmlns:w="js-lib.com/wood">
	<h2>Section Title</h2>
	<p>Section content...</p>
</article>
```

template.htm
```html
<article xmlns:w="js-lib.com/wood">
	<h2>Article Title</h2>
	<p>Article description.</p>
	<section w:editable="section"></section>
</article>
```

Page resulted from build.
```html
<body>
	<h1>Page Title</h1>
	<article>
		<h2>Article Title</h2>
		<p>Article description.</p>
		<section>
			<h2>Section Title</h2>
			<p>Section content...</p>
		</section>
	</article>
</body>
```

## Inline Syntax
There is a simplified syntax that uses only two files, aggregating page and the component template. In this case template content is declared inline, into page file.

![](images/inline-template.svg)

page.htm
```html
<body xmlns:w="js-lib.com/wood">
	<h1>Page Title</h1>
	<article w:template="template#section">
		<h2>Section Title</h2>
		<p>Section content...</p>
	</article>
</body>
```

template.htm
```html
<article xmlns:w="js-lib.com/wood">
	<h2>Article Title</h2>
	<p>Article description.</p>
	<section w:editable="section"></section>
</article>
```

Resulting built page is the same as in explicit syntax.

```html
<body>
	<h1>Page Title</h1>
	<article>
		<h2>Article Title</h2>
		<p>Article description.</p>
		<section>
			<h2>Section Title</h2>
			<p>Section content...</p>
		</section>
	</article>
</body>
```

