A reusable component, template or child component, can be designed for in place component customization. For that it defines named value placeholders using parameter references - `@param/name`. Parameter reference is text replaced by build tool and can be defined anywhere XML allows a text to appear.

```html
<h2>@param/name</h2>
```

Parent component should define values for all parameter references using `wood:param="name:value;*"` operator. This operator accepts as argument a list of parameters separated by semicolon (;). A parameter is a name, value tuplu separated by colon (:). Semicolon at the list end is optional.

## Inclusion

In example, child component has a parameter reference named _title_ used heading text content. This way section heading will be defined by parent component; is possible that may

```html
<!-- compo/section/section.htm -->
<!-- child component -->
<section class="section">
	<!-- parameter reference -->
	<h2>@param/title</h2>
</section>
```

```html
<!-- compo/article/article.htm -->
<!-- parent component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- child reference element -->
	<section wood:compo="compo/section" wood:param="title:Section Title"></section>
</article>
```

```html
<article>
	<section>
		<h2>Section Title</h2>
	</section>
</article>
```

## Template

```html
<!-- template/page/page.htm -->
<!-- template component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- parameter reference -->
	<h1>@param/title</h1>
	<!-- editable element -->
	<section wood:editable="section1"></section>
	<!-- editable element -->
	<section wood:editable="section2"></section>
</body>
```

Content component provides content for template editables. Layout root has `embed` tag and is not included into built layout.

```html
<!-- page/index/index.htm -->
<!-- content component -->
<embed wood:template="template/page" wood:param="title:Page Title" xmlns:wood="js-lib.com/wood">
	<!-- content element -->
	<section wood:content="section1"></section>
	<!-- content element -->
	<section wood:content="section2"></section>
</embed>
```

And here is the resulting page:
```html
<body>
	<h1>Page Title</h1>
	<section></section>
	<section></section>
</body>
```

## Template Fragment

```html
<!-- template/page/page.htm -->
<!-- template component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- parameter reference -->
	<h1>@param/title</h1>
	<!-- editable element -->
	<section wood:editable="section"></section>
</body>
```

Content component provides content for template editables. Layout root has `embed` tag and is not included into built layout.

```html
<!-- page/index/index.htm -->
<!-- content component -->
<section wood:template="template/page#section" wood:param="title:Page Title" xmlns:wood="js-lib.com/wood"></section>
```

And here is the resulting page:
```html
<body>
	<h1>Page Title</h1>
	<section></section>
</body>
```
## Inline Template
Attributes from inline content elements on parent component are merged with attributes from template editable elements, matching editable name.

In this case _target_ is the parent component whereas _source_ is the template. Therefore, on attribute name collision inline content elements from parent component takes precedence.

```html
<!-- page/article/article.htm -->
<!-- target page component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- inline template element -->
	<article wood:template="template/article">
		<!-- inline content element -->
		<section id="section1" class="inline1" wood:content="section1"></section>	
		<!-- inline content element -->
		<section id="section2" class="inline2" wood:content="section2"></section>	
	</article>
</body>
```

```html
<!-- template/article/article.htm -->
<!-- source template component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- editable element -->
	<section id="article1" class="editable1" wood:editable="section1"></section>
	<!-- editable element -->
	<section id="article2" class="editable2"  wood:editable="section2"></section>
</article>
```

On resulting layout, colliding _id_ attributes has value from parent component and _class_ attributes sum up both parent and template classes.

```html
<body>
	<article>
		<section id="section1" class="inline1 editable1"></section>
		<section id="section2" class="inline2 editable2"></section>
	</article>
</body>
```

## Inline Fragment
Inline fragment is an inline template with a single editable referred from content component by [template fragment](Template-Fragment) syntax. Attributes from inline template element on parent component are merged with attributes from template editable element.

In this case _target_ is the parent component whereas _source_ is the template. Therefore, on attribute name collision inline template element from parent component takes precedence.

```html
<!-- page/index/index.htm -->
<!-- target parent component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- inline template element -->
	<section id="section" class="inline" wood:template="template/article#section"></section>
</body>
```

```html
<!-- template/article/article.htm -->
<!-- source template component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- editable element -->
	<section id="article" class="editable" wood:editable="section"></section>
</article>
```

On resulting layout, colliding _id_ attribute has value from parent component and _class_ attribute sum up both parent and template classes.

```html
<body>
	<article>
		<section id="section" class="inline editable"></section>
	</article>
</body>
```

---
Last updated 8/9/2022.
