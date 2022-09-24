Component source files may contain at-meta references, for example a variable reference defined into a variables definition file. All at-meta references starts with _at_ character (@), hence the name.

There are three kinds of at-meta references: variables, resource files and layout parameters references. But all have the same [at-meta syntax](#at-meta-syntax): at-meta references have a type and a name separated by slash - `@type/name`.

```html
<body>
	<!-- variable reference -->
	<h1>@string/title</h1>
	<!-- resource reference -->
	<img src="@image/logo" />
</body>
```

## at-meta Syntax
Here is the formal at-meta reference syntax, for short at-meta syntax:

```BNF
reference = AT type SEP ?(path SEP) name
path      = 1*CH           ; optional path, for media files only
name      = 1*CH           ; reference name, unique in scope
; type is defined in references description table

; terminal symbols definition
AT  = "@"                 ; at-meta reference mark
SEP = "/"                 ; reference name and optional path separator
CH  = ALPHA / DIGIT / "-" ; character is US-ASCII alphanumeric and dash

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

Here are supported reference types:

| Type   | Family    | Description |
|--------|-----------|-------------|
| audio  | resource file    | The same as image but with audio content. |
| file   | resource file    | Generic file, for example license text file. |
| font   | resource file    | Font family file loaded from server and declared by `@font-face` style rule. |
| image  | resource file    | Image file stored on server and linked via URLs from source files. |
| link   | variable         | Links references to local or third part resources, mainly for `href` attribute. |
| param  | layout parameter | Layout parameter declared by child component and with value defined by parent. |
| string | variable         | Plain string values mainly for multi-languages support. |
| text   | variable         | Same as string but allows for HTML format. |
| tip    | variable         | Tool-tip value, usually for elements supporting `title` attribute. |
| video  | resource file    | The same as image but with video content. |

All at-meta references start with _at_ character (@). If _at_ character is to be present into source file content ad litteram need to repeating it, i.e. `@@`.

Anyway, build tool does silently ignore not recognized at-meta like expressions (starting with _at_ character but of unknown type or not strictly obeying at-meta syntax) so that escaping is necessary only if text matches the syntax described here.

## Samples
Here are sample usage cases. Note that at-meta references are text replaced and where source file syntax requires quotes (") they should be explicitly used.
 
```html
<!-- layout file -->
<section>
	<!-- string variable reference -->
	<h1>@string/title</h1>
	<!-- image reference and layout parameter reference -->
	<img src="@image/logo" title="@param/title" />
	<!-- HTML text reference -->
	<p>@text/message</p>
</section>
```

```css
/* layout style file */
body {
	/* image reference */
	background-image: url("@image/page-bg");
}
```

```javascript
// layout script file

// HTML text reference
this.section.innerHTML = "@text/message";
// audio stream reference
this.audio.src = "@audio/beep";
```

```xml
<!-- string variables definition file -->
<string>
	<!-- variable definition -->
	<app-name>Application</app-name>
	<!-- definition can include variable reference -->
	<app-description>@string/app-name description.</app-description>
</string>
```

## Processing
There is a source file reader with at-meta references processing; this class is a decorator for a characters stream reader. Beside standard reading it looks on the fly for at-meta references and text replace them with resolved values.

### Variables
A [variable](Variables) reference identify a variable defined into a [variables definition file](Variables#definition-file). In this case at-meta reference name uniquely identify the variable into its scope. 

Variable reference can be used in any component source file, including in variables definition files. Is legal for variable values to also contain references; this creates a tree of references that is traversed recursively in depth-first order. 

There are a number of methods invoked in a chain that creates this recursive variables reference scanning:
1. source reader discovers a variable reference and delegates reference handler,
2. reference handler retrieves value from variables definition file,
3. invokes references resolver with found value and return resolved value,
4. references resolver discovers a variable reference and delegates reference handler, back to 2,
5. repeat 2..4 till entire values tree is resolved.

Note that references resolver invocation, at point 3, implements recursive loop level guard.

### Resource Files
Being an at-meta annotation, resource reference syntax uses _at_ character (@) as prefix. Resource reference syntax is the same for both variables and resource files, no mater the source file type where reference is used. Anyway, variables definition files can contain references only to variables.

```BNF
reference = AT type SEP ?(path SEP) name
path      = 1*CH           ; optional path, for media files only
name      = 1*CH           ; resource name
; type is defined in references description table

; terminal symbols definition
AT  = "@"                 ; at-meta annotation mark
SEP = "/"                 ; reference name separator
CH  = ALPHA / DIGIT / "-" ; character is US-ASCII alphanumeric and dash

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

A resource reference is a pointer from a source file to a resource: [variable](Variables) or resource file - mostly media files. For example `@string/app-name` is the string variable _app-name_ with value defined into a [variables definition file](Variables#definition-file).

Reference has a resource type and a name - uniquely identifying the resource in its scope. Resource reference scope is the source file defining the reference plus project assets scope.

Regarding resource files, resource reference is a sort of abstract addressing. It does not identify precisely the file; extension and variants are not included into resource file reference name. Also resource file can be stored private into component directory or global into project assets. Anyway, resource file references support sub-directories, for example `@image/icon/logo`.

Source files can contain references to variables. Is legal for variable values to also contain references; this creates a tree of references that is traversed recursively in depth-first order. There are a number of methods invoked in a chain that creates this recursive reference scanning.

1. source reader discovers a variable reference and delegates reference handler,
2. reference handler retrieves value from variables instance,
3. invokes references resolver with found value and return resolved value,
4. references resolver discovers a variable reference and delegates reference handler, back to 2,
5. repeat 2..4 till entire values tree is resolved.

Note references resolver invocation, at point 3, implements recursive loop level guard.
 
### Layout Parameters
Component layouts can contain layout parameters defined by `@param/name` parameter reference syntax. For example a child section title provided by parent component.
 
```html
<!-- child component -->
<section>
	<h1>@param/title</h1>
</section>
```

Here is the formal syntax definition:
```BNF
reference = AT PARAM SEP name
name      = 1*CH            ; parameter name

; terminal symbols definition
AT    = "@"                 ; at-meta annotation mark
PARAM = "param"             ; parameter reference 
SEP   = "/"                 ; reference name separator
CH    = ALPHA / DIGIT / "-" ; character is US-ASCII alphanumeric and dash

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

When a component source reader discovers a parameter reference, retrieves named parameter value from layout parameters map and text replace parameter reference with its value. Layout parameters map is initialized beforehand and injected at source file reader instantiation.

Layout parameters map is initialized from `wood:param="name:value;*"` operator at component creation.

```html
<!-- parent component -->
<body xmlns:wood="js-lib.com/wood">
	<div wood:compo="compo/section" wood:param="title:Section Title"></div>
</body>
```

Parent component should define values for all parameter references, using wood:param="name:value;*" [operator](Operator#layout-parameters). Is parent component responsibility to match parameter names and number. Order is not relevant.
