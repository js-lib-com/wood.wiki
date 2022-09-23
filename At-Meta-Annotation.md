Component source files may contain meta annotations, for example string variables defined into a variables definition file. There are couple types of annotations but all starts with _at_ character (@), hence the name at-meta annotations, for short at-meta.

```html
<body>
	<h1>@string/title</h1>
	<img src="@image/logo" />
</body>
```

Currently supported at-meta annotations are: variables and resource files references, layout parameters references and expression evaluation.

## at-meta Syntax
Here is the formal at-meta annotation syntax:

```BNF
at-meta    = AT (meta | AT)
meta       = reference | parameter | evaluation
reference  = resource-type SEP ?(path SEP) name
parameter  = PARAM SEP name 
evaluation = EVAL expression

; terminal symbols definition
AT      = "@"       ; at-meta mark
SEP     = "/"       ; path separator
PARAM   = "param"   ; layout parameter reference
EVAL    = "eval"    ; expression evaluation identifier
```

All at-meta types start with _at_ character (@) but everyone has its own syntax; see below sections for details. If _at_ character is to be present into source file content ad litteram need to repeating it, i.e. `@@`.

Anyway, build tool does silently ignore not recognized expressions starting with _at_ character so that escaping is necessary only if text matches the syntax described here.

Here are sample usage cases. Note that at-meta annotations are text replaced and where source file syntax requires quotes (") they should be explicitly used.
 
```html
<section>
	<h1>@string/title</h1>
	<img src="@image/logo" title="@param/title" />
	<p>@text/message</p>
</section>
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
There is a source file reader with at-meta processing; this class is a decorator for a characters stream reader. Beside standard reading it looks on the fly for resource references and expressions evaluation described by at-meta syntax and invokes external reference handler, respective interpreter when discover them. Also inject layout parameters when encounter `@param/name` reference.

### Resource Reference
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

A resource reference is a pointer from a source file to a resource: [variable](Variables) or resource file - mostly media files. For example `@string/app-name` is the string variable _app-name_ with value defined into a [variables definition file](Component#variables-definition-file).

Reference has a resource type and a name - uniquely identifying the resource in its scope. Resource reference scope is the source file defining the reference plus project assets scope.

Regarding resource files, resource reference is a sort of abstract addressing. It does not identify precisely the file; extension and variants are not included into resource file reference name. Also resource file can be stored private into component directory or global into project assets. Anyway, resource file references support sub-directories, for example `@image/icon/logo`.

Here are supported reference types:

| Type | Description |
|------|-------------|
| string | Plain string values mainly for multi-languages support. |
| text   | Same as string but allows for HTML format. Text variable value is a HTML fragment that is imported in place of variable reference. For this reason it is valid only in places where child elements are legal. |
| color  | A reusable color, mainly for styles. Color format is that defined by CSS standard. |
| dimen  | A style dimension or position. It is a numeric value and units with format defined by CSS standard. |
| link   | Links references to local or third part resources, mainly for `href` attribute. |
| tip    | Tool-tip value, usually for elements supporting `title` attribute. |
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

### Expression Evaluation
Evaluation syntax has two parts: evaluation at-mark and expression using LISP prefix notation, e.g. `@eval(add @dimen/div-height 2px)`. Component source reader uses a meta builder to detect evaluations and extract expression that is passed to interpreter. 

```BNF
evaluation = AT expression
expression = OPEN opcode ?arguments CLOSE
opcode     = ADD | SUB | MUL
arguments  = SP argument *(SP argument) 
argument   = literal | expression
literal    = 1*VCHAR
 
; terminal symbols definition
AT    = "@"    ; at-meta annotation mark
OPEN  = "("    ; mark for expression open
CLOSE = ")"    ; mark for expression close
ADD   = "add"  ; generic sum for numeric values and string concatenation
SUB   = "sub"  ; substract numeric values
MUL   = "mul"  ; multiply numeric values

; numeric values can include measurement units
; SP and VCHAR are described by RFC5234, Appendix B.1
```

It is legal for expression to contain variable references - note `@dimen/div-height` from example; component source reader uses references resolver to resolve them before passing expression to interpreter. Note that reference resolver is step 4 from recursive reference scanning described by resource reference section.

Interpreter performs the actual expression evaluation and returns a not null and not empty value that is used by source reader to replace, on the fly, evaluation annotation from source file.

Expression evaluation logic supports numeric values with measurement unit. If present in expression, measurement unit is preserved in computed value. Be aware that is not legal to mix up measurement units.

Supported operations:

| Opcode | Operation | Description |
|--------|-----------|-------------|
| add    | Addition  | Generic sum for numeric values, numeric with measurement units and string concatenation. |
| sub    | Subtraction | Subtract one or more values, with optional measurement units from a given value. |
| mul    | Multiplication | Multiply two or many numeric values, with optional measurement units. |

Here are couple expressions sample and expected result. Notice it is illegal to use mixed measurement units.

| Expression     | Result  |
|----------------|---------|
| (mul 2px 20px) | 40px    |
| (mul 2 4 20px) | 160px   |
| (mul 2 20)     | 40      |
| (mul 2em 20px) | illegal |

Examples are on multiplication. For other operations things go pretty much the same.

---
Last updated 9/15/2022.
