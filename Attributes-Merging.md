In both aggregation and inheritance we have a _target_ component that reuses a component, in this context named _source_ component. Consequently, elements involved into these relations definition are named target and source elements.

These elements can have attributes and build tool takes care to merge them into resulting layout.

Merging algorithm follow these rules:
- all attributes from both target and source elements are copied into resulting layout,
- if attribute name collides target element takes precedence,
- for _class_ attributes create a set from all classes from both target and source elements, in no particular order.

On attributes name collision, the goal is to allow target component to overwrite reused component attributes, enabling in place customization.

## Inclusion
On components inclusion, attributes from child reference element on parent are merged with attributes from child component root element.

In this case _target_ is the parent component whereas _source_ is the child. Therefore, on attribute name collision child reference element from parent takes precedence.

```html
<!-- compo/article/article.htm -->
<!-- target parent component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- child reference element -->
	<section id="parent" class="text" wood:compo="compo/section"></section>
</article>
```

```html
<!-- compo/section/section.htm -->
<!-- source child component -->
<section id="child" class="section"></section>
```

On resulting layout, colliding _id_ attribute has value from parent component and _class_ attribute sum up both parent and child classes.

```html
<article>
	<section id="parent" class="section text"></section>
</article>
```

## Template
When using templates, attributes from editable elements on template are merged with attributes from content elements (from content component), matching editable name.

In this case _target_ is the content component whereas _source_ is the template. Therefore, on attribute name collision content elements from content component take precedence.

```html
<!-- template/page/page.htm -->
<!-- source template component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- editable element -->
	<section id="section1" class="section1" wood:editable="section1"></section>
	<!-- editable element -->
	<section id="section2" class="section2" wood:editable="section2"></section>
</body>
```

```html
<!-- page/index/index.htm -->
<!-- target content component -->
<embed id="content" wood:template="template/page" xmlns:wood="js-lib.com/wood">
	<!-- content element -->
	<section id="content1" class="text1" wood:content="section1"></section>
	<!-- content element -->
	<section id="content2" class="text2" wood:content="section2"></section>
</embed>
```

On resulting layout, colliding _id_ attribute has value from content component and _class_ attribute sum up both template and content classes.

```html
<body>
	<section id="content1" class="section1 text1"></section>
	<section id="content2" class="section2 text2"></section>
</body>
```

## Template Fragment
If template has a single editable there is the [template fragment](Template-Fragment) syntax. When using template fragment, attributes from editable element on template are merged with attributes from content element (from content component).

In this case _target_ is the content component whereas _source_ is the template. Therefore, on attribute name collision content element from content component takes precedence.

```html
<!-- template/page/page.htm -->
<!-- source template component -->
<body xmlns:wood="js-lib.com/wood">
	<!-- editable element -->
	<section id="section" class="section" wood:editable="section"></section>
</body>
```

```html
<!-- page/index/index.htm -->
<!-- target content component -->
<section id="content" class="text" wood:template="template/page#section" xmlns:wood="js-lib.com/wood"></section>
```

On resulting layout, colliding _id_ attribute has value from content component and _class_ attribute sum up both template and content classes.

```html
<body>
	<section id="content" class="section text"></section>
</body>
```

## Inline Template
Attributes from inline content elements on parent component are merged with attributes from template editable elements, matching editable name.

In this case _target_ is the parent component whereas _source_ is the template. Therefore, on attribute name collision inline content elements from parent component takes precedence.

```html
<!-- page/article/article.htm -->
<!-- target parent component -->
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
Inline fragment is an inline template with a single editable referred from parent component using [template fragment](Template-Fragment) syntax. Attributes from inline template element on parent component are merged with attributes from template editable element.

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
