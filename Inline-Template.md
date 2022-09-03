It is allowed to aggregate a component that on its turn implements a template.

![](images/inline-template-explicit.svg)

```html
<body xmlns:w="js-lib.com/wood">
	<h1>Page Title</h1>
	<section w:compo="compo/content"></section>
</body>
```


```html
<body xmlns:w="js-lib.com/wood">
	<h1>Page Title</h1>
	<section w:compo="compo/content"></section>
</body>
```
![](images/inline-template.svg)

```html
<section xmlns:w="js-lib.com/wood">
	<h2>Section Title</h2>
	<p w:editable="content"></p>
</section>
```

```html
<article xmlns:w="js-lib.com/wood">
	<h2>Article Title</h2>
	<section w:template="res/template/section#content">
		<p>Section content...</p>
	</section>
</article>
```
