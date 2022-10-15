A WOOD project is a collection of loosely structured [components](Component); a component's files are stored in a single directory and component directory location into project file system is not constrained. Excepting project [assets](#project-assets) and [theme](#theme-styles) there are no predefined directories. Because project [structure](#file-system) is user defined WOOD project is highly scalable and can accommodate developer style.

WOOD project has a root directory and all [paths](#file-path) are relative to this project root. By convention component name is the file path of the component directory. For example component _page/index_ has component directory _/$project/page/index_.



Every WOOD project should have two mandatory files, both on project root:
| File | Name  | Description |
|------|-------|-------------|
| project.xml | Project Descriptor |  Project global properties like locale, [media queries](#media-queries), etc. |
| .wood.properties | [Project Properties](#project-properties) | Local properties for WOOD tools, not saved on [VCS](Glossary#vcs). |

Project instance is initialized from {@link ProjectDescriptor}, but all descriptor properties have sensible default values, therefore descriptor is optional. There is also a mandatory project properties file that contains settings for WOOD tools. This properties file is private to local development context and usually is not saved to source code repository.

## Project Descriptor
Project descriptor is a XML file that contains global project properties similar in structure with [component descriptor](Component-Descriptor). In fact there may be properties present on both project and component descriptor, in which case component takes precedence.

Project descriptor file name is _project.xml_ and is located on project root.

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

## Project Properties
Project properties is a Java properties file, mandatory for all WOOD projects that contains local development environment properties. File is hidden and is not pushed on VCS. It is used by WOOD tools.

Project properties file name is _.project.properties_. Trailing dot is mandatory; it is a mark that file is intended to be hidden. And here is a sample: 

- .project.properties
```properties
runtime.home=D\:/runtime/
runtime.port=8080
runtime.name=tiny-store
```

Here is an excerpt of some common properties. A particular WOOD task may or may not need properties; see task manual for required properties description. 

| Property | Description |
|----------|-------------|
| runtime.home | Local runtime directory, e.g. Tomcat server base. |
| runtime.port | Local runtime listening port. |

## File System
Project is a not constrained tree of directories and files, source files, resource files - mostly media, variables definition files, and descriptors. Directories hierarchy is indeed not constrained but there are naming conventions for component files - see [component](Component) description.

It is recommended as good practice to have separated modules for user interface and back-end logic. Anyway, there are no constraints that impose this separation of concerns. It is, for example, allowed to embed WOOD project directories in a master Java project, perhaps Eclipse, e.g. a `lib` directory for both WOOD components and Java archives. Anyway, master project files must not use file extensions expected by this tool library and files name should obey syntax described by [file path](#file-path). Finally, there is the option to exclude certain directories from WOOD builder processing.

## File Path
File path identify project directories and files, usually component files like layout, styles and scripts. A file path is a standard Java file with couple syntax constrains: it is always relative to project root, always uses slash (/) for file separator, directory path is optional and file name supports [variants](#variants), separated by underscore.

### Syntax
Characters used by path segments and file base name are US-ASCII alphanumeric characters, dash and dot. Dot is allowed for file names with version, for example `js-lib-1.2.3.js`. Last dot is for extension. Underscore is reserved for variants separator and is not valid in names.

```bnf
file-path    = *path-segment base-name *variant DOT extension 
path-segment = 1*CH F-SEP
base-name    = 1*CH
variant      = V-SEP 1*(ALPHA / DIGIT / "-")
extension    = 1*(ALPHA / DIGIT)
 
; terminal symbols definition
F-SEP = "/"                         ; file separator is always slash
V-SEP = "_"                         ; variant separator is always underscore
DOT   = "."                         ; dot as file extension separator
CH    = ALPHA / DIGIT / "-" / "."   ; character is US-ASCII alphanumeric, dash and dot

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

### Variants
Variants qualify file path so that one can create group of files with the same semantic content but differently presented, e.g. string variables for multi-locale support.

Currently supported variants are locale and media queries for style files.

```bnf
variants    = +variant                   ; one or more variants
variant     = V-SEP (locale / viewport / device / orientation / style / theme)
locale      = language ?('-' country)    ; locale variant has language and optional country separated by dash
language    = 2ALPHA                     ; lower case ISO 639 alpha-2 language code 
country     = 2ALPHA                     ; upper case ISO 3166 alpha-2 country code
viewport    = (V-CODE / H-CODE) 3*4DIGIT ; viewport maximum width or height variant
device      = MOBILE / DESKTOP / TV-SET  ; the class of the device running web application
orientation = PORTRAIT / LANDSCAPE       ; device orientation 
style       = 1*APLHA S-CODE             ; site style variant has an arbitrary name with "-style" suffix
theme       = 1*APLHA T-CODE             ; site theme variant has an arbitrary name with "-theme" suffix

; terminal symbols definition
V-SEP     = "_"                          ; variant separator is underscore that is not valid in names
V-CODE    = "w"                          ; variant code for viewport maximum width
H-CODE    = "h"                          ; variant code for viewport maximum height
S-CODE    = "-style"                     ; site style variant code act as suffix
T-CODE    = "-theme"                     ; site theme variant code act as suffix
MOBILE    = "mobile"                     ; mobile device variant
DESKTOP   = "desktop"                    ; desktop device variant
TV-SET    = "tv-set"                     ; television set variant 
PORTRAIT  = "portrait"                   ; device is used in portrait mode, that is, vertical
LANDSCAPE = "landscape"                  ; device is used in landscape mode

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```

### Component Path
Component path is the [file path](#syntax) of the project directory where component files reside. Being a file path it is always relative to project root and always uses forward slash as path separator; anyway, component path cannot have variants. Component path can be also viewed as a sequence of path segments. Last path segment is usually known as component name.

For [widgets](Component#widget), component path is the layout file path but using file base name, that is, no variants or extension.

Component paths are used on layout files to declare [components relations](Component#layout-relations). Here is a sample usage: [wood:template](Operator#template-fragment) operator declares a reference to editable _body_ from template _template/page_, whereas [wood:compo](Operator#child-reference) operator is a reference to child component _compo/button_.

```html
<div wood:template="template/page#body">
	<div wood:compo="compo/button"></div>
</div>
```

Both _template/page_ and _compo/button_ are component paths. Their related directory path is _/$project/template/page/_, respective _/$project/compo/button/_.

## Site Layout

## Operator Naming
 
| Strategy | Name | Description |
|----------|------|-------------|
| ATTR | Attribute Name | Simple attribute name. Because it does not use prefix it is prone to name collision but is simple to use. |
| DATA_ATTR | Custom Attribute Name | Uses HTML custom attribute name, that is, prefixed with `data-`. This naming convention is a trade-off between simplicity to use and avoiding name collisions. |
| XMLNS | XML Namespace | This is default naming strategy and offer a clear separation for WOOD operator name space. Anyway, add complexity because name space should be declared with WOOD URI: `xmlns:wood="js-lib.com/wood"`. |

## Project Assets

## Theme Styles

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
