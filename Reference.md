Immutable resource reference. Simply put, a reference is a pointer from a source file to a resource, be it variable or media file. It has a resource type and a name - uniquely identifying the resource in its scope. Resource reference scope is the source file defining the reference plus global assets scope.

Regarding media files, resource reference is a sort of abstract addressing. It does not identify precisely the file; extension and variants are not included into media reference name. Also media file can be stored private into component directory or global into assets. Anyway, media file references support sub-directories, for example `@image/icon/logo`. There are methods to test and retrieve the file path, see {@link #hasPath()} and {@link #getPath()}.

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

As stated variables and media files can be referenced from any source file: layout, style, script or descriptors. Here are sample usage cases. Note that references are text replaced and where source file syntax requires quotes (") they should be explicitly used.
 
```html
<body>
	<h1>@string/title</h1>
	<img src="@image/logo" />
	<p>@text/message</p>
	. . .
</body>
```


```css 
body {
	width: {@literal @}dimen/page-width;
	background-image: url("@image/page-bg");
	background-color: {@literal @}color/page-color;
	. . .
}
```

```javascript
js.ua.System.alert("@string/exception");
this.setRichText("@text/message");
this.logo.setSrc("@image/logo");
this.audioPlayer.play("@audio/beep");
```
