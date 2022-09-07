Aggregation is the process of including a child component into a parent. It is a recursive process creating trees of components with arbitrary complexity.

For child components aggregation use wood:compo operator. There is also the option to define layout parameters with wood:param when declare template or child components. Layout parameters are used on template and child component allowing customizing a component reused in multiple places.

![](images/aggregation-concept.svg)

## Aggregation Anatomy
![](images/aggregation-anatomy.svg)

## Build Process
Build tool gets the component path for parent component and loads the child; remember that parent component has a reference to its children declared with `wood:compo="component/path"` operator. Then build tool replace component reference element with child component and takes care to merge attributes from child component root and parent child reference elements. If an attribute is present on both, parent component takes precedence.

If parameters are provided, see `wood:param="name=value;"` operator, build inject parameter value to child component - text replace `@param/name` variable from child with parameter value provided by parent.
 
Beside merging layout files build tool also copy scripts, styles and resources to site file system, for both parent and child components.

## Code Sample
Here is the HTML code for above diagram.

```html
<!-- parent component res/compo/article -->
<article xmlns:wood="js-lib.com/wood">
	<h1>Article Title</h1>
	<!-- child reference element -->
	<section wood:compo="res/compo/section" wood:param="title:Section Title"></section>
</article>
```

```html
<!-- child component res/compo/section -->
<section>
	<!-- parameter reference -->
	<h2>@param/title</h2>
	<p>Section content</p>
</section>
```

And here is the resulting page:

```html
<article>
	<h1>Article Title</h1>
	<section>
		<h2>Section Title</h2>
		<p>Section content</p>
	</section>
</article>
```
