Template allows for reusing layout by inheritance...

It is also known as _standalone template_ by contrast with [Inline Template](Inline-Template.md).

![](images/template-concept.svg)

## Template Anatomy
Template file contains a XML document with one or more editable elements. It is an abstract document that cannot be be used by itself to generate page.


![](images/multiple-editables.svg)

## Sample Code

```html
<body xmlns:wood="js-lib.com/wood">
	<h1>Page Title</h1>
	<section wood:editable="section"></section>
	<div class="dialog" wood:editable="dialog"></div>
</body>
```

```html
<embed wood:template="res/template/page" xmlns:wood="js-lib.com/wood">
    <section wood:content="section">
	    <h2>Section Title</h2>
	    <p>Section content...</p>
    </section>
    <div wood:content="dialog">
	    <div class="close"></div>
	    <form>
		    <input type="text" name="user-name" />
		    <input type="password" name="password" />
	    </form>	
	    <button>Save</button>
    </div>
</embed>
```

And here is the resulting page:

```html
<body>
	<h1>Page Title</h1>
	<section>
		<h2>Section Title</h2>
		<p>Section content...</p>
	</section>
	<div class="dialog">
		<div class="close"></div>
		<form>
			<input type="text" name="user-name" />
			<input type="password" name="password" />
		</form>	
		<button>Save</button>
	</div>
</body>
```
