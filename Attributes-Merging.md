In both aggregation and template we have source and target elements involved in relation definition. These elements can have attributes and build tool takes care to merge them into resulting layout.

If attributes collide the general rule is for source to take precedence.

## Aggregation
On aggregation attributes from child reference element on parent are merged with attributes from child component root element. On attribute name collision parent takes precedence.

```html
<!-- parent component compo/article -->
<article xmlns:wood="js-lib.com/wood">
	<!-- child reference element -->
	<section id="parent" class="text" wood:compo="compo/section"></section>
</article>
```

```html
<!-- child component compo/section -->
<section id="child" class="section"></section>
```

```html
<article>
	<section id="parent" class="section text"></section>
</article>
```

## Template
