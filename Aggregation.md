Aggregation is the process of including a child component into a parent. It is a recursive process creating trees of components with arbitrary complexity.

For child components aggregation use wood:compo operator. There is also the option to define layout parameters with wood:param when declare template or child components. Layout parameters are used on template and child component allowing customizing a component reused in multiple places.

![](images/aggregation-concept.svg)

## Aggregation Anatomy
![](images/aggregation-anatomy.svg)

## Code Sample
Here is the HTML code for above diagram.

`res/template/page/page.htm`
```html
<body xmlns:wood="js-lib.com/wood">
	<h1>Page Title</h1>
	<div wood:compo="res/compo/dialog" wood:param="title:Dialog Title"></section>
</body>
```

`res/compo/dialog/dialog.htm`
```html
<div>
	<div class="close"></div>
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
