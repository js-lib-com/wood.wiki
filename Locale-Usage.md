Usage example for project with multiple locale.

## Declare Locale
Locale support should be declared on [project descriptor](Project-Descriptor#locale). Locale format is usually [ISO two-letter code](https://en.wikipedia.org/wiki/ISO_639-1) but language with country code is supported. For example both `en` and `en-US` are valid locale. See [Locale format](Project#locale).

Locale declaration order maters: first locale is considered the default one. All files without locale variants are considered as default locale.

[WOOD tools](https://github.com/js-lib-com/wood-tasks/wiki) will generate a complete site for every locale defined in project descriptor. Sub-site name is exactly as declared, _en_ or _en-US_.

- project.xml
```xml
<project>
	<locale>en, ro</locale>
</project>
```

## Locale Variants
Lets consider a page with a reference to a string variable - `@string/title`.

- page/index/index.htm
```html
<body>
	<!-- string variable reference -->
	<h1>@string/title</h1>
</body>
```

On project assets we have string definition files. File without variants is considered default locale, in our case _en_. This is because on project descriptor first declared locale is indeed _en_.

- asset/string.xml
```xml
<string>
	<title>Page Title</title>
</string>
```

String definition file for _ro_ locale - Romanian language. If this locale is not declared on project descriptor, string definition file is ignored.

- asset/string_ro.xml
```xml
<string>
	<title>Titlu pagină</title>
</string>
```

## Site Layout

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
