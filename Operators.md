## Child Reference
In an aggregation relation, child reference is used by parent component to declare the child component path. It uses `wood:compo="component/path"` operator; this operator has a single argument, the child [component path](Project#component-path).

```html
<body xmlns:wood="js-lib.com/wood">
	<div wood:compo="res/compo/dialog"></section>
	...
</body>
```

## Template Reference
Template path operator uses syntax `wood:template="template/path"`

```html
<embed wood:template="res/template/page" xmlns:wood="js-lib.com/wood">
	...
</embed>
```

## Template Fragment
For templates with a single editable element is possible to merge those two operators into wood:template="template/path#editable-name". Please not the hash (#) character.

```html
<section class="section" wood:template="res/template/page#section" xmlns:wood="js-lib.com/wood">
	...
</section>
```

## Relation Parameters
Uses `wood:param="name:value;*"` operator. This operator accepts as argument a list of parameters separated by semicolon (;). A parameter is a name, value tuplu separated by colon (:). Semicolon at the list end is optional.

```html
<body xmlns:wood="js-lib.com/wood">
	<div wood:compo="res/compo/dialog" wood:param="title:Dialog Title"></section>
	...
</body>
```

```html
<div>
	<h3>@param/title</h3>
	...
</div>
```

## Editable Declaration

```html
<body xmlns:wood="js-lib.com/wood">
	...
	<section wood:editable="section"></section>
	...
</body>
```

## Editable Content

```html
<embed wood:template="res/template/page" xmlns:wood="js-lib.com/wood">
	<section wood:content="section">
		...
	</section>
</embed>
```
