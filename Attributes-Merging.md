In both aggregation and inheritance we have source and target elements involved in relation definition. These elements can have attributes and build tool takes care to merge them into resulting layout.

Merging algorithm follow these rules:
- all attributes from both source and target elements are copied into resulting layout,
- if attribute name collides source to takes precedence,
- for _class_ attributes add together all classes from both source and target elements, in no particular order.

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

On resulting layout, colliding _id_ attribute has value from parent component and _class_ attribute sum up both parent and child classes.

```html
<article>
	<section id="parent" class="section text"></section>
</article>
```

## Template
