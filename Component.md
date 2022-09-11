WOOD component, for short component, is a reusable unit similar to object from OOP. Component has visual appearance and properties, and behavior described in separated files: mandatory layout (.HTM) file and optional style (.CSS), script (.JS), descriptor (.XML) and resources (files - mostly media, and variables definition) files.

![](images/component-structure.svg)

All component files are stored in a single directory; by convention directory name is the component name. If component has only layout file there is no need for separated directory and such simplified component is known as [widget](#widget).

| File Pattern | Type | Description |
|--------------|------|-------------|
| ${compo-name}.htm | [HTML Layout](#html-layout) | graphical elements description |
| ${compo-name}.css | [CSS Style](#css-style) | styles regarding layout |
| ${compo-name}.js  | [JavaScript](#javascript) | component behavior and dynamic layout manipulations |
| ${compo-name}.xml | [Descriptor](#descriptor) | component descriptor |
| \*.xml  | [Variables](#variables) | variables declared with variable reference, e.g. `@string/name` |
| \*.\*    | [Resources](#resources) | resource files declared with resource references, e.g. @image/icon |

First four file types with component name as base name are collectively known as component core files. Core files plus variables definition files are all component source files. All source files may contain [references](Reference) to variables; core files only may contain references also to resource files.

There are two major kinds of component files: source files and resource files. Source files are those four with component name as base name plus variables definition files. All source files may contain [references](Reference) to variables or resource files - mostly media files.

When scanning project file for components, WOOD uses above file patterns, in listed order:
- searches for files with base name the same as parent directory name and with exact extension; these are core component files,
- read all other XML files and if root element tag is one recognized as variable, e.g. `string`; see [Variables](#variables) for supported types,
- resource files are 

## HTML Layout

## CSS Style
Component style regarding user interface layout, that is, dimensions and positions for graphical elements. It is forbidden to include visual (aspect) CSS styles into component style file. These rules should be managed by theme styles, global per application.

## JavaScript

## Descriptor
Component descriptor is a XML file storing component properties. Descriptor root element has a tag consistent with component type: `page`, `template` and `compo`. 

## Variables

| Type | Description |
|------|-------------|
| string | Plain string values mainly for multi-languages support |
| text   | Same as string but allows for HTML format. Text variable value is a HTML fragment that is imported in place of variable reference. For this reason it is valid only in places where child elements are legal. |
| color  | A reusable color, mainly for styles. Color format is that defined by CSS standard. |
| dimen  | A style dimension or position. It is a numeric value and units with format defined by CSS standard. |
| link   | Links references to local or third part resources, mainly for <code>href</code> attribute. |
| tip    | Tool-tip value. |

## Resources

| Type | Description |
|------|-------------|
| image | Image file stored on server and linked via URLs from source files, be it layout, style or script. |
| audio | The same as image but with audio content. |
| video | The same as image but with video content. |
| font  | Font family file loaded from server and declared by <code>@font-face</code> style rule. |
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
