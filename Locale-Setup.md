Locale support should be declared on project descriptor.

- project.xml
```xml
<project>
	<locale>en, ro</locale>
</project>
```

- page/index/index.htm
```html
<body>
	<h1>@string/title</h1>
</body>
```

- asset/string.xml
```xml
<string>
	<title>Page Title</title>
</string>
```

- asset/string_ro.xml
```xml
<string>
	<title>Titlu pagină</title>
</string>
```

- site/en/index.htm
```html
<HTML lang="en">
	<HEAD>
		...
	</HEAD>
	<BODY>
		<H1>Page Title</H1>
	</BODY>
</HTML>
```

- site/ro/index.htm
```html
<HTML lang="ro">
	<HEAD>
		...
	</HEAD>
	<BODY>
		<H1>Titlu pagină</H1>
	</BODY>
</HTML>
```
