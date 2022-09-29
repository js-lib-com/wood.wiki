WOOD recognizes as good practice and uses W3C separation of concerns: HTML files for layout description and CSS files for styles. Anyway, WOOD goes a step further and divide styles into _layout styles_ - rules for component layout dimension and position, and _aspect styles_ that deals with application visual aspect also known as theme.

Layout styles are part of component core file whereas aspect styles are stored on project theme directory. It is not allowed to use aspect styles on component. This clear distinction assure consistent look and avoid style rules specificity misuse and rule conflicts by overwriting.

To sum up, in a WOOD project we can find CSS style files in one of the two places:
- _layout styles_ on [component](Component#layout-style) directories,
- _aspect styles_ on [project theme](Project#theme-styles) directory.

Style files syntax is _almost_ standard CSS, including [variables](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) and [calc function](https://developer.mozilla.org/en-US/docs/Web/CSS/calc). 

It is _almost_ because of media files references; media file path is not known till build is performed - which depends on target site directories structure, and is not possible to include media files by file path. For a discussion about references see [Resource References](At-Meta-Reference#resource-files).
    
In sample code `@image/background` is a reference to an image file located into component directory or global assets. By convention media file reference is the file name but without extension. References `@dimen/desktop-width` and `@color/text-color` are variables declared into XML files from component directory or global assets. For a discussion about references see [References](References).

```css
body {
	background-image: url(@image/background);
}
```

## Page Inclusion Order
While aggregating components into site pages build tool takes care to collect style files, usually in a separated directory but this depends on target site directories structure. Also, on generated pages header uses [external resource link](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) to include related style files.

When browser loads the page, CSS files order mater because CSS styles allow for rule overriding. The first rule of thumb when processing styles is to always include parent component styles __after__ child styles. This is to avoid children overriding parent styles by accident.

The second WOOD rule is to include project theme styles __before__ component layout styles. This one is to avoiding overriding layout styles by global theme styles.

And rule number three is to include third party styles __first__ in order to avoiding overriding project own styles. 

Here is summarized styles inclusion order:
1. external links defined by project descriptor
2. [links](Component-Descriptor#link-descriptors) defined by page component descriptor
3. reset.css from project themes, if any
4. fx.css from project themes, if any
5. rest of [theme styles](Project#theme-styles) - theme styles are in no particular order since they are independent of each other
6. component [layout styles](Component#layout-style) - first use child styles then the parent ones

Reset and effect style files are optional.

## Media Queries
Media queries allow for different layout styles based on device properties, for example screen width and height. For that, a block of CSS rules are controlled by an expression like `@media screen and (min-width:1200px)`; browser will process CSS rules only if device fulfill media query, in example screen wider than 1200px. For details see [Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries).

WOOD allows to split media queries styles on style [file variants](File-Variants) with custom alias, for example `page/index/index_portrait.css`. In order to use a media query file variant it should be declared on [project descriptor](Project#media-queries), _media-query_ element; _alias_ attribute is the file variant and _expression_ attribute is media feature always related to _screen_ media type.

```xml
<project>
	...
	<media-queries>
		<media-query alias="portrait" expression="orientation: portrait" />
		<media-query alias="lgd" expression="min-width: 1200px" />
		<media-query alias="mdd" expression="max-width: 992px" />
		<media-query alias="smd" expression="max-width: 768px" />
		<media-query alias="xsd" expression="max-width: 560px" />
		<media-query alias="h700" expression="max-height: 700px" />
	</media-queries>
	...
</project>
```

Here is a page template _template/page_ with base style `template/page/page.css` and two media query variants: `template/page/page_lgd.css` and `template/page/page_smd.css`.

- template/page/page.css
```css
body {
	width: 1000px;
}
```

- template/page/page_lgd.css 
```css
body {
	width: 600px;
}
```

- template/page/page_smd.css
```css 
body {
	width: 400px;
}
```

Resulting CSS file will include all media query variants in media query blocks, using expression from media queries definition from project descriptor.

```css
body {
	width: 1000px;
}

@media screen and (min-width:1200px) {
body {
	width: 600px;
}
}

@media screen and (max-width:768px) {
body {
	width: 400px;
}
}
```

## Style Namespace
CSS styling is intrinsically complex. WOOD component based approach breaks complexity in manageable units but is prone to name collision and style overriding. Now, overriding can be on purpose but also by accident and for complex sites can be hard to detect.

In order to avoid accidental overriding WOOD uses namespace for component CSS style file. A namespace is simple an unique name used as CSS class that prefixes all style rules related to component. Name uniqueness should be ensured by developer, perhaps based on components hierarchy.

- page/index/index.htm
```html
<body class="index" xmlns:wood="js-lib.com/wood">
	<div class="header"></div>

	<div wood:compo="lib/list-view"></div>

	<div class="footer"></div>
</body>
```

- page/index/index.css
```css
.index .header {
	background-color: red;
}
```

- lib/list-view/list-view.htm
```html
<div class="list-view"></div>
```

- lib/list-view/list-view.css
```css
.list-view .header {
	background-color: green;
}
```

```html
<body xmlns:wood="js-lib.com/wood">
	<div class="page-index">
		<div class="header"></div>
	</div>

	<div wood:compo="lib/list-view"></div>

	<div class="page-index">
		<div class="footer"></div>
	</div>    
</body>
```

When including child widgets, parent should avoiding using global namespace. Instead every parent section should use namespace on its direct scope. In example below do not use `ro-gnotis-userpage` class on `body` element but to first and last `div` elements.

```ascii
    +------------------------------+    <body>                                       user-page.css
    | +--------------------------+ |      <div class="ro-gnotis-userpage">           .ro-gnotis-userpage .header {
    | | .ro-gnotis-userpage      | |        <div class="header"></div>                 background-color: red;
    | | +----------------------+ | |      </div>                                     } 
    | | | .header              | | |       
    | | +----------------------+ | |      <div wood:widget="lib/list-view"></div>    list-view.css
    | +--------------------------+ |                                                 .js-widget-listview .header {
    |                              |      <div class="ro-gnotis-userpage">             background-color: green;
    | +--------------------------+ |        <div class="footer"></div>               }
    | | .js-widget-listview      | |      </div>    
    | | +----------------------+ | |    </body>
    | | | .header              | | |
    | | +----------------------+ | |
    | +--------------------------+ | 
    |                              |
    | +--------------------------+ |
    | | .ro-gnotis-userpage      | | 
    | +--------------------------+ |
    +------------------------------+
```

In depicted context, user page has an header section and include a list view widget somewhere below. List view has its own header. Into generated page, WOOD includes widget style before parent style. This way parent is able to customize widget style, although this technique may be controversial since breaks encapsulation.

Resulting style, after browser processing, may look like:

```css
.js-widget-listview .header {
	background-color: green;
}
.ro-gnotis-userpage .header {
	background-color: red;
}    
```

If `ro-gnotis-userpage` class would be global on `body` element the parent header style would override list view header and its color would be red instead of green.

----

A component has private resources that could be referenced from source files. This is true for component style too. A style source can use variables, declared into variables declaration XML files. Also media file references can be used, for example background images. Style variables and media files references are first style pre-processing support.
    
In sample code `@image/background` is a reference to an image file located into component directory or global assets. By convention media file reference is the file name but without extension. References `@dimen/desktop-width` and `@color/text-color` are variables declared into XML files from component directory or global assets. For a discussion about references see [References](References).

```css
body {
	background-image: url(@image/background);
	width: @dimen/desktop-width;
	color: @color/text-color;
}
```

There is also support for responsive design, styles based on media queries - for now only viewport width. A style file can have variant, for example, `compo_w800.css`. When processed, content from that file is appended to base `page.css` in a media query block for `max-width` of 800px.

In example, base style has center text align and styles for devices less than 800px uses left align.
    
- compo.css
```css
header {
	position: absolute;
	text-align: center;
}
```
    
- compo_w800.css
```css
header {
	text-align: left;
}
```

Resulting style file will merge both base and variant style files with media query prefix for styles from variant. For details about media query processing see [Style Reader](#style-reader).
    
- compo.css
```css
header {
	position: absolute;
	text-align: center;
}
    
@media screen and (max-width : 800px) {
	header {
		text-align: left;
	}
}
```
