Multiple editables...

![](images/multiple-editables.svg)

```html
<body xmlns:w="js-lib.com/wood">
	<h1>Page Title</h1>
	<section w:editable="section"></section>
	<div class="dialog" w:editable="dialog"></div>
</body>
```

```html
<embed w:template="res/template/page" xmlns:w="js-lib.com/wood">
    <section w:content="section">
	    <h2>Section Title</h2>
	    <p>Section content...</p>
    </section>
    <div w:content="dialog">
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
		<div class="dialog">
			<div class="close"></div>
			<form>
				<input type="text" name="user-name" />
				<input type="password" name="password" />
			</form>	
			<button>Save</button>
		</div>
	</section>
</body>
```
