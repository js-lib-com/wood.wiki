WOOD component, for short component, is a reusable unit similar to object from OOP. Component has visual appearance, properties and behavior described in separated files: mandatory layout (.HTML) file and optional style (.CSS), script (.JS), resources (e.g. media files but not limited to) and descriptor files.

All component files are stored in a single directory; by convention directory name is the component name. If component has only layout file there is no need for separated directory and such simplified component is known as widget.

```
./compo/section/section.htm
               +section.css
               +section.js
               +section.xml    
```