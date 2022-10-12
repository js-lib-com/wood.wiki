### Abstract Component
A component that is not completely defined and cannot be used for pages generation or for inclusion as child component. A template is an abstract component.

### Aggregation
An [WOOD](#wood) [component](#component) can include child components in a tree hierarchy of not limited complexity. Child components are referenced by their [component path](#component-path) using WOOD operator `wood:compo="component/path"`.

Aggregation is an OOP term whereas in WOOD parlance is known as inclusion.

### at-meta Reference
Component source files can contain references to variables, resource files and layout parameters, all using the same [at-meta Syntax](#at-meta-syntax), from where the name is derived.

### at-meta Syntax
Syntax using _at_ character ('@') as prefix for references declarations. It is used on component's source files to declare references to variables, resource files and layout parameters. For example `@string/app-name` is the string variable _app-name_ with value defined into a [variables definition file](#variables-definition-file).

### Build Process
[WOOD](#wood) build process creates web site files from project components - resulting files being standard HTML and related styles, scripts and media files. Build process reads [component](#component) source files and resources from project, consolidates them into pages and write to the [target file system](#target-file-system). Takes care to include style and script files into the proper order on generated page header.

### Child Component
In an aggregation relation, child component is the included one. Any concrete component can be child component; there is no special operator to mark a component as child. Anyway note that template is an abstract component therefore cannot qualify as child component.

### Child Reference
Child reference element, for short child reference, is an element from parent component that declare an aggregation. It is used to declare child component path, using `wood:compo="component/path"` operator. Optionally, child reference element can define layout parameters with `wood:param="name:value;*"` operator.

Child reference and child component root elements should have the same tag name.

### Component
[WOOD](#wood) component, for short component, is a reusable unit similar to object from [OOP](#oop). Component has visual appearance, properties and behavior described in separated files: mandatory layout (.HTML) file and optional style (.CSS), script (.JS), resources (e.g. media files but not limited to) and descriptor files. 

All component files are stored in a single directory; by convention directory name is the component name. If component has only layout file there is no need for separated directory and such simplified component is known as [widget](#widget).

### Component Path
[Component](#component) directory path relative to [WOOD](#wood) project root, also known as component [qualified name](#qualified-name). It is usually called [template path](#template-path) if referring a [template](#template) component. 

It always uses forward slash as path separator and is always relative. For [widget](#widget), component path is the layout file path but using file base name, that is, not extension.

Component path is used by [WOOD](#wood) operators to reference components, e.g. `wood:compo="component/path"` or `wood:template="template/path"`.

### Component Root
Component root element is the root of its layout file. Note that a component always has at least layout file.

### Content Component
A specialized [component](#component) that define content for [editable elements](#editable-element) from a [template](#template). A content component extends or realizes the template. Without content component template is abstract and cannot be used for [page](#page) generation.

Root element from content component layout is named [content embed](#content-embed).

### Content Embed
Layout file root element from a [content component](#content-component). It declares the reference to [template](#template) using operator `wood:template="template/path"` and contains content child elements for template [editables](#editable-element). Child content element has a reference to editable element declared with operator `wood:content="editable-name"`.

This root element has the tag `embed`, from which it borrows the name. Its only purpose is to declare template reference and is not included into generated page. Also all attributes declared into `embed` element are discarded.

### Editable Element
An element from a [template](#template) marked with operator `wood:editable="editable-name"`. It is a placeholder and should be empty. Template layout supports multiple editable elements but their name should be unique on template scope.

### Inclusion
WOOD term for OOP [aggregation](#aggregation).

### Inheritance
Is a concept borrowed from [OOP](#oop). We can say that a [content component](#content-component) _inherits_ layout elements declared on [template](#template).

[Template](#template) is the WOOD term for OOP inheritance.

### Inline Template
A [template](#template) used inside a [component](#component) with content declared inline. It is a simplified syntax replacing an aggregation and an inheritance. See [Inline Template](Inline-Template).

### Layout
User interface structure, especially graphical elements dimensions and positions. WOOD uses HTML to describe layout. Layout file is mandatory for all [WOOD](#wood) [components](#component).

### OOP
Object Oriented Programming is a programming paradigm that uses objects to model reality. An object has properties and behavior. Similarly, a [WOOD](#wood) [component](#component) has properties, appearance and behavior tied together in a reusable unit.

### Page
A [component](#component) whose layout root is the `<body>` tag or inherits from a [template](#template) that whose layout root is the `<body>` tag.

### Qualified Name
Component qualified name is an alias for [component path](#component-path).

### Target File System
Target file system defines the directories structure for the web site files. It is created by [build process](#build-process). Different file systems structures are supported but a default implementation exists.

### Template
A template [component](#component), for short template, is a [component](#component) whose layout has [editable elements](#editable-element) acting as placeholders. A template is an abstract component and cannot be used for pages [build](#build-process); it requires a component describing the [editable elements](#editable-element) content.

### Template Fragment
A simplified reference syntax for [templates](#template) with a single [editable element](#editable-element). Canonical template usage requires two operators: `wood:template="template/path"` for template component reference and `wood:content="editable-name"` for editable element name. 

For templates with a single editable element it is allowed to merge those two operators in a single one using URL fragment notation, hence the name, e.g. `wood:template="template/path#editable-name"`. See [template fragment description](Template-Fragment)

### Template Path
[Component path](#component-path) when referring to a [template](#template) component.

### Variables Definition File
An XML file with a flat list of child elements, every element defining a variable: element tag is the variable name and element text content is the variable value. Variables are grouped by types: string, text, color, dimen, link and tip; XML root element tag is this variable type. A variable is referenced from component's source files using [at-meta](#at-meta-syntax) syntax.

### VCS
Version Control System - a fancy name for Git server ;-).

### Widget
A primitive [component](#component) that has only layout file therefore does not require a separated directory. For example a select with options initialized and reused in multiple pages. An widget can be used only for inclusion and uses the same `wood:compo="component/path"` operator as normal component.

### WOOD
WOOD stands for __Web Object Oriented Development__ and is a command line [build](#build-process) tool for user interfaces, based on W3C technologies - HTML and CSS, and plain ECMA Script. Its main goals are fighting complexity via decomposition and improved code reusability.

---
Last updated 9/5/2022.
