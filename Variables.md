Variables hold name/value pairs that can be referenced from component source files. In addition to having a name, variable belongs to a [type](variable-types); so to fully refer a variable one need to know both type and name. Variables references are defined using [meta annotations](At-Meta-Annotation#resource-reference) syntax.

For example, variable `@string/title` for a page heading has type _string_ and name _title_; it is text replaced by build tool with variable value declared into a [variables definition file](#definition-file).

- page/index/index.htm
```html
<body>
	<h1>@string/title</h1>
</body>
```

A variables has a scope; its name is private to a component. Is legal for variables from different component to have the same name. Beside component private variables there are [project asset](Project#project-assets) variables; these are global and visible on all components so their name should be unique per project.

Component variable can overwrite a global variable. Value retrieving logic attempts first to get variable value from component variables and only on value miss tries project asset variables. Also, when [locale](#localization) is requested, attempt first to retrieve that locale and if not found uses default.

## Definition File
Variables referenced by component sources should be defined into a _variables definition file_. It is a XML file with [variable type](#variable-types) as root element tag; this implies that all variables from a file have the same type. 

The name of the variables definition file is not constrain but usually is variables type or at least should suggest this type. Anyway, this file name supports [file variants](File-Variants), especially useful for [localization](#localization).

Here is a string variables definition file inside the component _page/index_. We have here a variable _title_ with value _Index Page_. This variable is referenced by above component layout file - _page/index/index.htm_.

- page/index/string.xml
```xml
<string>
	<title>Index Page</title>
</string>
```

Build tool will text replace variable reference `@string/title` from above component layout file with value from definition file. Resulting layout snippet:

- site/index.htm
```html
<BODY>
	<H1>Index Page</H1>
</BODY>
```

## Variable Types
A variable has a type that constrains the variable value pattern. Currently supported types are listed below.

| Type   | Description |
|--------|-------------|
| string | Plain string values mainly for multi-languages support. |
| text   | Same as string but allows for HTML format. Text variable value is a HTML fragment that is imported in place of variable reference. For this reason it is valid only in places where child elements are legal. |
| color  | A reusable color, mainly for styles. Color format is that defined by CSS standard. |
| dimen  | A style dimension or position. It is a numeric value and units with format defined by CSS standard. |
| link   | Links references to local or third part resources, mainly for `href` attribute. |
| tip    | Tool-tip value, usually for elements supporting `title` attribute. |

### String Variables
These variables are plain string values.

- page/index/string.xml
```xml
<string>
	<title>Index Page</title>
</string>
```

- page/index/index.htm
```html
<body>
	<h1>@string/title</h1>
</body>
```

- site/index.htm
```html
<BODY>
	<H1>Index Page</H1>
</BODY>
```

### Text Variables

- page/index/text.xml
```xml
<text>
	<call-to-action>
		<h3>Become member of @string/logo-type community.</h3>
		<ul>
			<li>Be a pro-active part of community driven development process.</li>
			<li>Control learning circle for your self or help less experienced followers.</li>
		</ul>
	</call-to-action>
</text>
```

- page/index/index.htm
```html
<body>
	<section>@text/call-to-action</section>
</body>
```

- site/index.htm
```html
<BODY>
	<SECTION>
		<H3>Become member of kids (a)cademy community.</H3>
		<UL>
			<LI>Be a pro-active part of community driven development process.</LI>
			<LI>Control learning circle for your self or help less experienced followers.</LI>
		</UL>
	</SECTION>
</BODY>
```

### Color Variables

### Dimension Variables

### Link Variables

### Tool-tip Variables

## Localization
