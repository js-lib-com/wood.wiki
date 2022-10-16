Usage example for project with multiple locale.

## Declare Locale
Locale support should be declared on [project descriptor](Project-Descriptor#locale). Locale format is usually [ISO two-letter code](https://en.wikipedia.org/wiki/ISO_639-1) but language with country code is supported. For example both `en` and `ro-RO` are valid locale. See [Locale format](Project#locale).

Locale declaration order maters: first locale is considered the default one. All files without locale variants are considered as default locale.

[WOOD tools](https://github.com/js-lib-com/wood-tasks/wiki) will generate a complete site for every locale defined in project descriptor. Sub-site names are exactly as declared, _en_ and _ro-RO_. The same goes for _lang_ attribute from HTML element.

- project.xml
```xml
<project>
	<locale>en, ro-RO</locale>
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

Here is string definition file for Romanian locale. If this locale would not be declared on project descriptor, this string definition file would be ignored.

Note that is not mandatory for locale file variant to be spelled exactly as declared on project descriptor. In this case declared locale is _ro-RO_ whereas locale variant is _ro_. String definition file could also be _asset/string_ro-RO.xml_; be aware on operating system with case sensitive file names.

- asset/string_ro.xml (asset/string_ro-RO.xml)
```xml
<string>
	<title>Titlu pagină</title>
</string>
```

## Site Layout
[WOOD tools](https://github.com/js-lib-com/wood-tasks/wiki) produces two sub-sites, one for every locale declared on project descriptor, see [locale declaration](#declare-locale).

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

- site/ro-RO/index.htm
```html
<HTML lang="ro-RO">
	<HEAD>
		...
	</HEAD>
	<BODY>
		<H1>Titlu pagină</H1>
	</BODY>
</HTML>
```
