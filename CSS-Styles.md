A component has private resources that could be referenced from source files. This is true for component style too. A style source can use variables, declared into variables declaration XML files. Also media file references can be used, for example background images. Style variables and media files references are first style pre-processing support.
    
In sample code `@image/background` is a reference to an image file located into component directory or global assets. By convention media file reference is the file name but without extension. References `@dimen/desktop-width` and `@color/text-color` are variables declared into XML files from component directory or global assets. For a discussion about references see [References](References).

```css
body {
	background-image: url(@image/background);
	width: @dimen/desktop-width;
	color: @color/text-color;
}
```

WOOD supports styles mixin or inclusssion. Mixin allows for style reusing: declare generic style rules with a name in a styles variable XML file and insert where appropriate. In below example `window` style rules from `styles.xml` are inserted into `compo.css`.

- compo.css
```css
header {
	position: absolute;
	@style/window
	text-align: center;
}
```
    
- styles.xml
```xml
<window>
	<background-color>@color/page-header-bg</background-color>
	<width>50%</width>
	<height>@dimen/page-header-height</height>
</window>
```
After processing resulting style file will look like:

```css
header {
	position: absolute;
	background-color: @color/page-header-bg;
	width: 50%;
	height: @dimen/page-header-height; 
	text-align: center;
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

Resulting style file will merge both base and variant style files with media query prefix for styles from variant. For details about media query processing see {@link js.wood.StyleReader}.</p>
    <pre>
    compo.css
    header {
        position: absolute;
        text-align: center;
    }
    
    {@literal @}media screen and (max-width : 800px) {
    header {
        text-align: left;
    }
    }
    </pre>

    <h5>Style Namespace</h5>
    <p>HTML styling is intrinsically complex. WOOD component based approach breaks complexity in manageable units but is prone to name collision and style overriding. Now, overriding can be on purpose but also by accident and for complex sites can be hard to detect.</p>
    <p>In order to avoid accidental overriding WOOD uses namespace for component CSS style file. A namespace is simple an unique name used as element class that prefixes all style rules related to component. Name uniqueness should be ensured by developer but a good practice is to use component script class converted to dash case. For example ro.gnotis.UserPage is converted to ro-gnotis-userpage.</p>
    <p>
        When including child widgets, parent should avoiding using global namespace. Instead every parent section should use namespace on its direct scope. In example below do not use <code>ro-gnotis-userpage</code> class on <code>body</code> element but to first and last <code>div</code> elements.
    </p>
    <pre>
    +------------------------------+    &lt;body&gt;                                       user-page.css
    | +--------------------------+ |      &lt;div class="ro-gnotis-userpage"&gt;           .ro-gnotis-userpage .header {
    | | .ro-gnotis-userpage      | |        &lt;div class="header"&gt;&lt;/div&gt;                 background-color: red;
    | | +----------------------+ | |      &lt;/div&gt;                                     } 
    | | | .header              | | |       
    | | +----------------------+ | |      &lt;div wood:widget="lib/list-view"&gt;&lt;/div&gt;    list-view.css
    | +--------------------------+ |                                                 .js-widget-listview .header {
    |                              |      &lt;div class="ro-gnotis-userpage"&gt;             background-color: green;
    | +--------------------------+ |        &lt;div class="footer"&gt;&lt;/div&gt;               }
    | | .js-widget-listview      | |      &lt;/div&gt;    
    | | +----------------------+ | |    &lt;/body&gt;
    | | | .header              | | |
    | | +----------------------+ | |
    | +--------------------------+ | 
    |                              |
    | +--------------------------+ |
    | | .ro-gnotis-userpage      | | 
    | +--------------------------+ |
    +------------------------------+
    </pre>
    <p>In depicted context, user page has an header section and include a list view widget somewhere below. List view has its own header. Into generated page, WOOD includes widget style before parent style. This way parent is able to customize widget style, although this technique may be controversial since breaks encapsulation.</p>
    <p>Resulting style, after browser processing, may look like:</p>
    <pre>
    .js-widget-listview .header {
      background-color: green;
    }
    .ro-gnotis-userpage .header {
      background-color: red;
    }    
    </pre>
    <p>
        If <code>ro-gnotis-userpage</code> class would be global on <code>body</code> element the parent header style would override list view header and its color would be red instead of green.
    </p>

    <h5>Encapsulation and Privacy</h5>
    <p>
        Encapsulation is achieved by structuring project user interface in self-containing components. A component is fully defined and possess all resources it needs. A direct side effect is that an component is unit testing friendly, see <a href="#testing">Unit Testing</a> section. Also component acts as a name space. For example, an image from a component may have the same name as an image from another component.
    </p>
    <p>
        Build and preview processes search for variables and media files only inside component directory. This ensure one can freely change resources from a component without the risk of breaking other components. Anyway, if one really needs global resources there is project <code>asset</code> directory just for that.
    </p>

## Style Reader
Style file reader adds style variants, as media queries sections, to given base style file. This class is used in conjunction with SourceReader, see sample code below. Style reader appends media sections to style file and source reader resolves at-meta references. Both tasks are processed on the fly, while style file content is reading.

Be it a component `res/page` with a base style file `res/page/page.css`. Also, component has two style file variants, namely `res/page/page_w1200.css` and `res/page/page_w800.css`.

```
FilePath styleFile = project.getFile("res/page/page.css");
Files.copy(new SourceReader(new StyleReader(styleFile)), ...
```

Resulting style file would be something like snippet below. First <code>body</code> rule set is from base style file `res/page/page.css` whereas the other two are from style variants, `res/page/page_w1200.css` respective `res/page/page_w800.css`. Please notice relation between file path variant and `max-width` expression from media query.

```css
body {
	width: 1000px;
}

@media screen and (max-width:1200px) {
	body {
		width: 600px;
	}
}

@media screen and (max-width:800px) {
	body {
		width: 400px;
	}
}
