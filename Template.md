`res/template/page/page.htm`

```html
<body xmlns:w="js-lib.com/wood">
	<h1>@param/title</h1>
	<section w:editable="section"></section>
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
`res/page/home/home.htm`

```html
<section w:template="res/template/page" w:param="title:Page Title" xmlns:w="js-lib.com/wood">
	<h2>Section Title</h2>
	<p>Section content...</p>
	<div w:compo="res/compo/dialog" w:param="title:Dialog Title"></div>
</section>
```