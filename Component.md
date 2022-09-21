WOOD component, for short component, is a reusable core unit similar to object from OOP. Component has visual appearance and properties, and behavior described in separated files: mandatory layout (.HTM) file and optional layout style (.CSS), script (.JS), descriptor (.XML) and resources (files - mostly media, and variables definition) files. Anyway, for page components descriptor is mandatory, even if empty; it is used by build tool to recognize a component as page.

![](images/component-structure.svg)

All component files are stored in a single directory; by convention directory name is the component name. If component has only layout file there is no need for separated directory and such simplified component is known as [widget](#widget).

| File Pattern | Type | Description |
|--------------|------|-------------|
| ${compo-name}.htm | [HTML Layout](#html-layout) | graphical elements description |
| ${compo-name}.css | [Layout Style](#layout-style) | CSS styles regarding component layout |
| ${compo-name}.js  | [JavaScript](#javascript) | behavior and dynamic layout manipulations |
| ${compo-name}.xml | [Descriptor](#descriptor) | component descriptor |
| \*.xml  | [Variables](#variables) | variables declared with variable reference, e.g. `@string/name` |
| \*.\*    | [Resources](#resources) | resource files declared with resource references, e.g. @image/icon |

First four file types, those with component name as base name are collectively known as component's core files. Core files plus variables definition files are component's source files. 

All source files may contain [at-meta annotations](At-Meta-Annotation):

| At-Meta Annotation Type | Scope |
|-------------------------|-------|
| references to variables defined into variables definition files | all source files |
| references to resource files | component core files |
| references to layout parameters | component layout files |
| evaluation expression | all source files |

When processing project file for components, WOOD uses next rules:
- core files are loaded by file name with __exact__ extension form above table,
- variables definition files are XML files that have root element tag recognized as a [variable](#variables),
- all at-meta annotations from source files are resolved on the fly, while reading file content - there is a special source file reader for that.

## HTML Layout
HTML layout is a core component file, the only one mandatory. Layout merely describes dimension and position of graphical elements whereas visual aspects are defined using CSS styles. Component layout uses pure HTML code. 

Note that layout HTML is working closely with CSS layout related styles; HTML code just declares the types of the graphical elements and the overall structure whereas the actual dimensions and positions are declared on CSS file using [layout related style](#layout-style).

### Layout Relations
Component relations are implemented into layout files. In fact, when we discuss about component relations we are in fact speaking about layout relations.

| Relation | Description |
|----------|-------------|
| [Component Inclusion](Component-Inclusion) | The process of inserting a child component into a parent. It can be a recursive process allowing creation of trees of arbitrary complexity. |
| [Template](Template) | A template component has editable elements acting as placeholders; content components provide layout for template editables. For example, a template for site pages may have navigation bar and footer, that are inherited by all pages, and editable content sections provided by each page. |
| [Template Fragment](Template-Fragment) | Simplified template invocation syntax for templates with a single editable element. |
| [Inline Template](Inline-Template) | A template used inside a component with content declared inline. It is a simplified syntax replacing an aggregation and an inheritance. |

### Layout Operators
All WOOD [operators](Operator) are used on layout files. Operators are declared using well known HTML attributes syntax; there is no programing language mixed in. There are three syntax variants, formally known as operator naming strategy, defined per [project](Project#Naming-Strategy):

- Attribute Name: simple attribute name. Because it does not use prefix it is prone to name collision but is simple to use.
```html
<article>
	<section compo="compo/section" param="title:Section Title"></section>
</article>
```

- Custom Attribute Name: uses HTML custom attribute name, that is, prefixed with `data-`. This naming convention is a trade-off between simplicity to use and avoiding name collisions.
```html
<article>
	<section data-compo="compo/section" data-param="title:Section Title"></section>
</article>
```

- XML Namespace: this is default naming strategy and offer a clear separation for WOOD operator name space. Anyway, add complexity because name space should be declared with WOOD URI: `xmlns:wood="js-lib.com/wood"`.
```html
<article xmlns:wood="js-lib.com/wood">
	<section wood:compo="compo/section" wood:param="title:Section Title"></section>
</article>
```

### Layout Parameters
HTML layout supports [layout parameters](Layout-Parameters) that allows in place component customization. For that it defines named value placeholders using parameter references - `@param/name`.

Parameter reference is text replaced by build tool and can be defined anywhere XML allows a text to appear.

```html
<!-- child component -->
<div>
	<!-- parameter reference -->
	<h3>@param/title</h3>
	...
</div>
```

Parent component should define values for all parameter references, using `wood:param="name:value;*"` [operator](Operator#layout-parameters).
```html
<!-- parent component -->
<body xmlns:wood="js-lib.com/wood">
	...
	<!-- child component reference with parameter -->
	<div wood:compo="compo/dialog" wood:param="title:Dialog Title"></section>
	...
</body>
```

## Layout Style
[Component layout](#html-layout) file defines overall structure but the actual dimensions and positions of constituent graphical elements is described into separator CSS file.

For pure separation of concerns and avoiding styles conflict, WOOD does not allow to include visual (aspect) CSS styles into component style file. These rules should be managed by theme styles, global per application.

### Responsive Design
WOOD style files supports [variants](File-Variants) for media queries used to adapt component layout to the screen sizes, technique known as [responsive design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design).

A style file can have variant, for example, `template/page/page_w1200.csss`. When processed, content from that file is appended to base `template/page/page.css` in a media query block. Both file variant and media query expression are defined on [project descriptor](Project#media-queries).

- template/page/page.css
```css
body {
	width: 1000px;
}
```

- template/page/page_w1200.csss 
```css
body {
	width: 600px;
}
```

Resulting style file will merge both base and variant style files with media query prefix for styles from variant. The exact expression used for media query is defined into [project media queries](Project#media-queries) section, in example `max-width:1200px`, and always uses `screen` media type.

```css
body {
	width: 1000px;
}

@media screen and (max-width:1200px) {
body {
	width: 600px;
}
}
```

For details see [Responsive Design](Responsive-Design).

### CSS Variables
CSS variables, also knows as [custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties), are supported by component layout styles. Usually variables are declared on _var.css_ file from [project theme](Project#theme-styles) directory on `:root` pseudo-class. Its probably a good idea to keep variables grouped by types.

- theme/var.css
```css
/** dimensions */
:root {
	--bar-height: 3rem;
	...
}

/** font sizes */
:root {
	--font-size: 15px;
	...
}

/** colors */
:root {
	--danger-color: #d94d48;
	...
}
```

CSS variables can be referred only from CSS style files, with standard syntax `var(--variable)` and is text replaced by browser.

- template/page/page.css
```css
.top-menu {
	height: var(--bar-height);
}
```

## JavaScript
WOOD uses plain ECMA Script to define component behavior and for dynamic manipulation of the component layout. There is no restriction on version as long it is supported by target browsers.

Component behavior is mainly implemented using event handlers registered to browser scripting engine whereas layout manipulation is achieved via the CSS classes. Whenever reasonable, developer is advised to avoid direct assignment of the CSS styles and to refrain from direct DOM manipulation.

JavaScript files are component source files and supports all [at-meta annotations](At-Meta-Annotation) less layout parameter reference.

```javascript
this.section.innerHTML = "@text/message";
this.logo.src = "@image/logo";
this.audioPlayer.src = "@audio/beep";
document.title = "@string/app-name";
```

Although it does not make too much sense at-meta expression evaluation is supported too.

Core JavaScript file is included automatically into generated page header. Component supports supplementary JavaScript files but they should be declared on component [descriptor](#descriptor) using syntax `<script src="compo/path/script.js" />`. For third party JavaScript files replace _src_ value with full URL.

## Descriptor
Component descriptor is a XML file storing component properties. Descriptor root element has a tag consistent with component type: `page`, `template` and `compo`. If descriptor is missing component type is assumed `compo`.

Descriptor is mandatory only for page components. It should be present even if it is empty; build tool uses it to recognize a component as page.
```xml
<page></page>
```

| Tag | Property | Description |
|-----|----------|-------------|
| title | Page Title | Title injected into generated page header. |
| description | Page Description | Description injected into page meta. |
| metas | Page Meta | |
| links | Resource Link | |
| scripts | Include Script |
| group | Resources Group | resources group on which this component belongs |

### Meta Descriptors

```xml
<metas>
	<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0"></meta>
</metas>
```

### Link Descriptors

```xml
<links>
	<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css"></link>
</links>
```

### Script Descriptors

```xml
<scripts>
	<script append-to-head="true" src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
</scripts>
```

## Variables

| Type | Description |
|------|-------------|
| string | Plain string values mainly for multi-languages support |
| text   | Same as string but allows for HTML format. Text variable value is a HTML fragment that is imported in place of variable reference. For this reason it is valid only in places where child elements are legal. |
| color  | A reusable color, mainly for styles. Color format is that defined by CSS standard. |
| dimen  | A style dimension or position. It is a numeric value and units with format defined by CSS standard. |
| link   | Links references to local or third part resources, mainly for `href` attribute. |
| tip    | Tool-tip value. |

TODO: variables definition files

## Resource Files

| Type | Description |
|------|-------------|
| image | Image file stored on server and linked via URLs from source files, be it layout, style or script. |
| audio | The same as image but with audio content. |
| video | The same as image but with video content. |
| font  | Font family file loaded from server and declared by `@font-face` style rule. |
| file  | Generic file, for example license text file. |

## Widget
Widget is a primitive [component](#component) that has only layout file therefore does not require a separated directory. For this reason we commonly refer widget's layout file as _widget file_.

For example a select with options initialized and reused in multiple pages. An widget can be used only for inclusion and parent component uses the same `wood:compo="component/path"` operator as for normal component.

Even if an widget is not reused between multiple parent components, using a widget instead of inline coding helps in HTML code maintainability, e.g. a select with a long list of options. It is recommended to store such 'private' widget inside component directory, although strictly speaking widget is not one of the component files, see [Subcomponent](#subcomponent).

## Subcomponent
It is allowed to store a component directory inside another component. Usually these components are in an aggregation relation but is not mandatory. 

Here we have a parent component _compo/article_. Inside its directory we store a child component _compo/article/section_.

- compo/article/article.htm
```html
<!-- parent component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- child reference element -->
	<section wood:compo="compo/article/section"></section>
</article>
```

- compo/article/section/section.htm
```html
<!-- child component -->
<section></section>
```

Subcomponents can be used for [widgets](#widget) too: it is allowed to store the widget file inside a component directory.

Here we have a parent component _compo/article_. Inside its directory we store a widget file _compo/article/select/select.htm_, with component path  _compo/article/select_.

- compo/article/article.htm
```html
<!-- parent component -->
<article xmlns:wood="js-lib.com/wood">
	<!-- child reference element -->
	<section wood:compo="compo/article/select"></section>
</article>
```

- compo/article/select/select.htm
```html
<!-- child component -->
<select>
	<option>...</option>
</select>
```

Using subcomponents allows to 'hide private components' but there is no formal constraint. It is merely a good practice recommendation but not enforced by build tool.

Note that subcomponents, be it component directories or widget files, are not strictly part of component; when searching for component files subcomponents are ignored.

## Resources Group
Components can be declared on named resources groups. Build tool uses this group name as context path. For example, login page can be declared on `WEB-INF` group so that it becomes private.
