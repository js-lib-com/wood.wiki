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

`res/template/page/page.htm`
```html
<!-- parent component -->
<body xmlns:wood="js-lib.com/wood">
	<h1>Page Title</h1>
	<!-- child reference element -->
	<div wood:compo="res/compo/dialog" wood:param="title:Dialog Title"></section>
</body>
```

`res/compo/dialog/dialog.htm`
```html
<!-- child component -->
<div>
	<div class="close"></div>
	<!-- parameter reference -->
	<h3>@param/title</h3>
	<form>
		<input type="text" name="user-name" />
		<input type="password" name="password" />
	</form>	
	<button>Save</button>
</div>
```

And here is the resulting page:

```html
<body>
	<h1>Page Title</h1>
	<div>
		<div class="close"></div>
		<h3>Dialog Title</h3>
		<form>
			<input type="text" name="user-name" />
			<input type="password" name="password" />
		</form>	
		<button>Save</button>
	</div>
</body>
```
