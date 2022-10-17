
```xml
<project>
	<name>tiny-strore</name>
	<operators>XMLNS</operators>

	<asset-dir>asset</asset-dir>
	<theme-dir>theme</theme-dir>
	<build-dir>target/site</build-dir>
	<exclude-dirs>target/</exclude-dirs>

	<locale>en-US</locale>
	...
	<media-queries>
		<media-query alias="portrait" expression="orientation: portrait" />
		...
	</media-queries>

	<head>
		<meta http-equiv="X-UA-Compatible" content="IE=9; IE=8; IE=7; IE=EDGE"></meta>
		<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0"></meta>
		...
	</head>
</project>
```

Here is a summary of currently implemented properties, by tag.

| Tag            | Property             | Default          | Description |
|----------------|----------------------|------------------|-------------|
| authors        | Authors              | empty list       | Comma separated list of project authors. |
| asset-dir      | Project Assets       | res/asset        | [File path](Project#file-path) of the directory containing project assets. |
| build-dir      | Build Directory      | build            | File path of the project directory where pages are generated. |
| description    | Page Description     | page title       | Description injected into page meta description. |
| exclude-dirs   | Excluded Directories | empty list       | Comma separated list of directories excluded by WOOD tools. |
| favicon        | HTML Favicon         | favicon.ico      | File path to project favicon file. |
| link           | Resource Link        | empty list       | References to resources, mostly style files. |
| locale         | Locales              | en               | Comma separated list of project locales. |
| manifest       | PWA Manifest         | manifest.json    | PWA manifest file path, relative to project root. |
| media-query    | Media Queries        | empty list       | Media queries definitions for responsive design. |
| meta           | Page Meta            | empty list       | Generic metadata elements copied into page header. |
| operators      | Operators Naming     | DATA_ATTR        | WOOD operators naming strategy. |
| package        | Package              | empty string     | Qualified package name used to identify the project on Maven coordinates. |
| script         | Include Script       | empty list       | Reference to JavaScript files or embedded script. |
| service-worker | PWA Service Worker   | ServiceWorker.js | File path to script implementing PWA service worker. |
| theme-dir      | Project Theme        | theme            | Project theme directory. |
| title          | Page Title           | project basename | Title injected into generated page header, <title> element. |

## Authors

## Project Assets

## Build Directory

## Page Description

## Excluded Directories

## HTML Favicon

## Resource Link

## Locale
For multi-language project, developer should declare the list of  (comma separated) locale using `<locale>` element. If locale element is missing project supports only `en`. Locale are used as file [variants](Project#locale).

```xml
<project>
	<locale>en, ro-RO</locale>
</project>
```

Locale format is usually [ISO two-letter code](https://en.wikipedia.org/wiki/ISO_639-1) but language with country code is supported. Both `en` and `ro-RO` are valid locale.

Locale declaration order maters: first locale is considered the default one. All files without locale variants are considered as default locale.

[WOOD tools](https://github.com/js-lib-com/wood-tasks/wiki) will generate a complete site for every locale defined in project descriptor. Sub-site names are exactly as declared, _en_ and _ro-RO_. The same goes for _lang_ attribute from HTML element. See [Locale Usage](Locale-Usage).

Sub-site is generated even if the declared locale is never used for any file variant. In this case default locale is considered.

## PWA Manifest

## Media Queries

```xml
<project>
	...
	<media-queries>
		<media-query alias="portrait" expression="orientation: portrait" />
		<media-query alias="lgd" expression="min-width: 1200px" />
		<media-query alias="mdd" expression="max-width: 992px" />
		<media-query alias="smd" expression="max-width: 768px" />
		<media-query alias="xsd" expression="max-width: 560px" />
		<media-query alias="h700" expression="max-height: 700px" />
	</media-queries>
	...
</project>
```

## Page Meta

## Operator Naming
 
| Strategy | Name | Description |
|----------|------|-------------|
| ATTR | Attribute Name | Simple attribute name. Because it does not use prefix it is prone to name collision but is simple to use. |
| DATA_ATTR | Custom Attribute Name | Uses HTML custom attribute name, that is, prefixed with `data-`. This naming convention is a trade-off between simplicity to use and avoiding name collisions. |
| XMLNS | XML Namespace | This is default naming strategy and offer a clear separation for WOOD operator name space. Anyway, add complexity because name space should be declared with WOOD URI: `xmlns:wood="js-lib.com/wood"`. |

## Include Script

## PWA Service Worker

## Project Theme

## Page Title

