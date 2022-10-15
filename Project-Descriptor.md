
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

| Tag            | Property            | Default     | Description |
|----------------|---------------------|-------------|-------------|
| authors        | Authors             | empty list  | Comma separated list of project authors. |
| asset-dir      | Project Assets      | res/asset   | [File path](Project#file-path) of the directory containing project assets. |
| build-dir      | Build Directory     | build       | File path of the project directory where pages are generated. |
| description    | Page Description    | page title  | Description injected into page meta description. |
| exclude-dirs   | Exclude Directories | empty list  | Comma separated list of directories to be excluded by WOOD tools. |
| favicon        | HTML Favicon        | favicon.ico | File path to project favicon file. |
| link           | Resource Link       | empty list  | References to resources, mostly style files. |
| locale         | | |
| manifest       | | |
| media-query    | | |
| meta           | Page Meta        | Generic metadata elements copied into page header. |
| operators      | | |
| package        | | |
| script         | Include Script   | Reference to JavaScript files or embedded script. |
| service-worker | | 
| technology     | | |
| theme-dir      | | |
| title          | Page Title       | Title injected into generated page header, <title> element. |
