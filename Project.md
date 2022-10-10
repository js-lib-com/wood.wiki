A WOOD project is a collection of loosely coupled components. It has a root directory and all paths are relative to this project root. Project instance is initialized from {@link ProjectDescriptor}, but all descriptor properties have sensible default values, therefore descriptor is optional. There is also a mandatory project properties file that contains settings for WOOD tools. This properties file is private to local development context and usually is not saved to source code repository.

Project is a not constrained tree of directories and files, source files - layouts, styles, scripts, medias and variables, and descriptors. Directories hierarchy is indeed not constrained but there are naming conventions for component files - see {@link Component} class description.

It is recommended as good practice to have separated modules for user interface and back-end logic. Anyway, there are no constraints that impose this separation of concerns. It is, for example, allowed to embed WOOD project directories in a master Java project, perhaps Eclipse, e.g. a <code>lib</code> directory for both WOOD components and Java archives. Anyway, master project files must not use file extensions expected by this tool library and files name should obey syntax described by {@link FilePath}. Finally, there is the option to exclude certain directories from WOOD builder processing.

## File System

## Site Layout

## Project Properties

- .project.properties
```properties
runtime.home=D\:/runtime/
runtime.port=8080
runtime.name=tiny-store
```

## Component Path
Component path, also known as component qualified name is the component directory path, relative to project root. It always uses forward slash as path separator and is always relative. For widgets, component path is the layout file path but using file base name, that is, not extension.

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
