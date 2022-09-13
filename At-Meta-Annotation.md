Component source files may contain meta annotations, for example a string variable defined into a variables definition file. There are couple types of annotations but all starts with _at_ character (@), hence the name at-meta annotations, for short at-meta.

```html
<body>
	<h1>@string/title</h1>
</body>
```

Currently supported at-meta annotations are: variables and resource files references, layout parameters references and expression evaluation.

## at-meta Syntax
Here is the formal at-meta annotation syntax:

```BNF
at-meta    = AT (meta | LITERAL)
meta       = reference | parameter | evaluation
reference  = resource-type SEP ?(path SEP) name
parameter  = PARAM SEP name 
evaluation = EVAL expression

; terminal symbols definition
AT      = "@"       ; at-meta mark
SEP     = "/"       ; path separator
LITERAL = "literal" ; uses _at_ character ad litteram
PARAM   = "param"   ; layout parameter reference
EVAL    = "eval"    ; expression evaluation identifier
```

All at-meta types start with _at_ character (@) but every at-meta type has its own syntax; see below sections for details. If _at_ character is to be present into source file content ad litteram need to escape it using `@literal` syntax. 

Anyway, build tool does silently ignore not recognized expressions starting with _at_ character. This is useful for example on CSS @media queries.

---

A resource reference, or simply reference, is a pointer from a source file to a resource: variable or resource file - mostly media files. Reference uses [at-meta syntax](#at-meta-syntax), for example `@string/app-name` is the string variable _app-name_ with value defined into a [variables definition file](Component#variables).

Note that, for uniformity, [at-meta syntax](#at-meta-syntax) is also used for layout parameters and expression evaluation. Anyway, when use term _reference_ is for resources references.

Reference has a resource type and a name - uniquely identifying the resource in its scope. Resource reference scope is the source file defining the reference plus project assets scope.

Regarding resource files, resource reference is a sort of abstract addressing. It does not identify precisely the file; extension and variants are not included into resource file reference name. Also resource file can be stored private into component directory or global into project assets. Anyway, resource file references support sub-directories, for example `@image/icon/logo`.

## at-meta Syntax
Reference syntax uses _at_ character (@) as prefix and is known as at-meta syntax. This syntax is the same for both variables and resource files, no mater the source file type where reference is used. Anyway, variables definition files can contain references only to variables.

For uniformity, the same syntax is also used for layout parameters and expression evaluation.

```BNF
at-meta    = AT meta
meta       = reference | parameter | evaluation
reference  = resource-type SEP ?(path SEP) name
parameter  = PARAM SEP name 
evaluation = EVAL expression
; for complete reference description see Resource Reference section
; for parameters details see Layout Parameters section
; expression is defined by Expression Evaluation section

; terminal symbols definition
AT    = "@"      ; at-meta mark
SEP   = "/"      ; path separator
PARAM = "param"  ; layout parameter reference
EVAL  = "eval"   ; expression evaluation identifier
```

Here are sample usage cases. Note that references are text replaced and where source file syntax requires quotes (") they should be explicitly used.
 
```html
<body>
	<h1>@string/title</h1>
	<img src="@image/logo" />
	<p>@text/message</p>
</body>
```


```css 
body {
	width: @dimen/page-width;
	height: @eval(mul @dimen/page-width 0.5);
	background-image: url("@image/page-bg");
	background-color: @color/page-color;
}
```

```javascript
js.ua.System.alert("@string/exception");
this.setRichText("@text/message");
this.logo.setSrc("@image/logo");
this.audioPlayer.play("@audio/beep");
document.title = "@string/app-name";
```

```xml
<string>
	<app-name>Application</app-name>
	<app-description>@string/app-name description.</app-description>
</string>
```

## Processing
There is a source file reader with at-meta processing; this class is a decorator for a characters stream reader. Beside standard reading it looks for resource references and expressions evaluation described by at-meta syntax and invokes external reference handler, respective interpreter when discover them. Also inject layout parameters when encounter `@param/name` reference.

As mentioned, at-meta annotations define both references (to variables, resource files and layout parameters) and evaluations.

### Resource Reference


```BNF
reference = MARK resource-type SEP ?(path SEP) name
path      = 1*CH           ; optional path, for media files only
name      = 1*CH           ; resource name
; resource-type is defined in reference type description table

; terminal symbols definition
MARK = "@"                 ; reference mark
SEP  = "/"                 ; reference name separator
CH   = ALPHA / DIGIT / "-" ; character is US-ASCII alphanumeric and dash

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

Here are supported reference types:

| Type | Description |
|------|-------------|
| string | Plain string values mainly for multi-languages support. |
| text   | Same as string but allows for HTML format. Text variable value is a HTML fragment that is imported in place of variable reference. For this reason it is valid only in places where child elements are legal. |
| color  | A reusable color, mainly for styles. Color format is that defined by CSS standard. |
| dimen  | A style dimension or position. It is a numeric value and units with format defined by CSS standard. |
| link   | Links references to local or third part resources, mainly for `href` attribute. |
| tip    | Tool-tip value. |
| image  | Image file stored on server and linked via URLs from source files, be it layout, style or script. |
| audio  | The same as image but with audio content. |
| video  | The same as image but with video content. |
| font   | Font family file loaded from server and declared by `@font-face` style rule. |
| file   | Generic file, for example license text file. |

Source files can contain references to variables. Is legal for variable values to also contain references; this creates a tree of references that is traversed recursively in depth-first order. There are a number of methods invoked in a chain that creates this recursive reference scanning.

1. source reader discovers a variable reference and delegates reference handler,
2. reference handler retrieves value from variables instance,
3. invokes references resolver with found value and return resolved value,
4. references resolver discovers a variable reference and delegates reference handler, back to 2,
5. repeat 2..4 till entire values tree is resolved.

Note references resolver invocation, at point 3, implements recursive loop level guard.
 
### Layout Parameters
Component layouts can contain layout parameters defined by `@param/name` parameter reference. When source reader discovers a parameter reference, retrieves named parameter value from layout parameters map and text replace parameter reference with its value. Layout parameters map is initialized beforehand and injected at source file reader instantiation.

Layout parameters map is initialized from `wood:param="name:value;*"` operator at component creation.

Example of layout parameters usage for component inclusion and template. 
```html
<div wood:compo="compo/list-view" wood:param="caption:Users Info"></div>
 
<div wood:template="template/dialog#body" wood:param="name:user-edit;caption:Edit User;"></div>
```

### Expression Evaluation
Evaluation syntax is described above, here is a sample: `@eval(add @dimen/div-height 2px)`. It has two parts: evaluation at-mark and expression using LISP prefix notation. Source reader uses a meta builder to detect evaluations and extract expression that is passed to interpreter. 

At this point is legal for expression to contain resource references - note `@dimen/div-height` from example; source reader uses references resolver to resolve them before passing expression to interpreter. Note that reference resolver is step 4 from recursive reference scanning described by resource reference section.

Interpreter performs the actual expression evaluation and returns a not null and not empty value that is used by source reader to replace, on the fly, evaluation annotation from source file.
