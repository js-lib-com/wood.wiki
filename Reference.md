Simply put, a reference is a pointer from a source file to a resource, be it variable, or resource file - mostly media files. It has a resource type and a name - uniquely identifying the resource in its scope. Resource reference scope is the source file defining the reference plus global assets scope.

Regarding media files, resource reference is a sort of abstract addressing. It does not identify precisely the file; extension and variants are not included into media reference name. Also media file can be stored private into component directory or global into assets. Anyway, media file references support sub-directories, for example `@image/icon/logo`.

## Syntax
Reference syntax is described below. This syntax is the same, no mater the source file type where reference is used: layout, style, script or descriptors.

```BNF
reference = MARK resource-type SEP ?(path SEP) name
path      = 1*CH           ; optional path, for media files only
name      = 1*CH           ; resource name
; resource-type is defined by {@link ResourceType}, to lower case

; terminal symbols definition
MARK = "@"                 ; reference mark
SEP  = "/"                 ; reference name separator
CH   = ALPHA / DIGIT / "-" ; character is US-ASCII alphanumeric and dash

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

As stated, variables and media files can be referenced from any source file: layout, style, script or descriptors. Here are sample usage cases. Note that references are text replaced and where source file syntax requires quotes (") they should be explicitly used.
 
```html
<body>
	<h1>@string/title</h1>
	<img src="@image/logo" />
	<p>@text/message</p>
	...
</body>
```


```css 
body {
	width: @dimen/page-width;
	background-image: url("@image/page-bg");
	background-color: @color/page-color;
	...
}
```

```javascript
js.ua.System.alert("@string/exception");
this.setRichText("@text/message");
this.logo.setSrc("@image/logo");
this.audioPlayer.play("@audio/beep");
```

## Processing
There is a source file reader with @meta, also known as at-meta, processing. This class is a decorator for a characters stream reader. Beside standard reading it looks for resource references and expressions evaluation described by at-meta syntax and invokes external reference handler, respective interpreter when discover them. Also inject layout parameters when encounter `@param/name` reference.

As mentioned, at-meta annotations define both references and evaluations. General syntax is described here.

```BNF
at-meta    = AT meta
meta       = reference | parameter | evaluation
reference  = resource-type SEP ?(path SEP) name
parameter  = PARAM SEP name 
evaluation = EVAL expression
; for complete reference description see {@link Reference}
; for parameters details see {@link LayoutParameters}
; expression is defined by {@link com.jslib.wood.eval.Expression}

; terminal symbols definition
AT    = "@"      ; at-meta mark
SEP   = "/"      ; path separator
PARAM = "param"  ; layout parameter reference
EVAL  = "eval"   ; expression evaluation identifier
```

### Resource Reference
Source files can contain references to variables. Is legal for variable values to also contain references; this creates a tree of references that is traversed recursively in depth-first order. There are a number of methods invoked in a chain that creates this recursive reference scanning.
1. source reader discovers a variable reference and delegates reference handler,
2. reference handler retrieves value from variables instance,
3. Variables#get(String, Reference, FilePath, IReferenceHandler) invokes value references resolver with found value,
4. references resolver discovers a variable reference and delegates reference handler, back to 2,
5. repeat 2..4 till entire values tree is resolved.

Note that variables value getter, at point 3, implements recursive loop level guard.
 
### Layout Parameters
Component layouts can contain layout parameters defined by <code>@param</code> parameter references. When source reader discover a parameter reference uses {@link #layoutParameters} to retrieve named parameter value and text replace parameter reference with its value. Layout parameters map is initialized beforehand and injected via constructor {@link SourceReader#SourceReader(FilePath, LayoutParameters, IReferenceHandler)}.

Layout parameters map is initialized from <code>wood:param</code> operator at component creation.
 
```html
<div wood:compo="compo/list-view" wood:param="caption:Users Info"></div>
 
<div wood:template="template/dialog#body" wood:param="name:user-edit;caption:Edit User;class:js.dialog.Dialog"></div>
```

As stated layout parameters are the operand for <code>wood:param</code> operator; see {@link LayoutParameters} for layout parameters syntax.

### Expression Evaluation
Evaluation syntax is described above, here is a sample: `@eval(add @dimen/div-height 2px)`. It has two parts: evaluation at-mark and expression using LISP prefix notation. Source reader uses a meta builder to detect evaluations and extract expression that is passed to interpreter. 

At this point is legal for expression to contain resource references - note `@dimen/div-height` from example; source reader uses references resolver to resolve them before passing expression to interpreter. Note that reference resolver is step 4 from recursive reference scanning described by resource reference section.

Interpreter performs the actual expression evaluation and returns a not null and not empty value that is used by source reader to replace, on the fly, evaluation annotation from source file.
