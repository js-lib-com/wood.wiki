## File System

## Component Path
Component path, also known as component qualified name is the component directory path, relative to project root. It always uses forward slash as path separator and is always relative. For widgets, component path is the layout file path but using file base name, that is, not extension.

## Operator Naming
 
| Strategy | Name | Description |
|----------|------|-------------|
| ATTR | Attribute name | Simple attribute name. Because it does not use prefix it is prone to name collision but is simple to use. |
| DATA_ATTR | Custom attribute name | Uses HTML custom attribute name, that is, prefixed with `data-`. This naming convention is a trade-off between simplicity to use and avoiding name collisions. |
| XMLNS | XML name space | This is default naming strategy and offer a clear separation for WOOD operator name space. Anyway, add complexity because name space should be declared with WOOD URI: `xmlns:wood="js-lib.com/wood"`. |
