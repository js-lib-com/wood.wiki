### Component
A reusable ... . A component should have at least layout (.HTML) file and optional style (.CSS), script (.JS), resources and descriptor files.

### Content Component
A component defining content for editable elements from a template. A content component extends or realizes the template. Without content component template is abstract and cannot be used for page generation.

### Inline Template
A template used inside a component with content declared inline. It is a simplified syntax replacing an aggregation and an inheritance.

### Template
A template component, for short template, is a component whose layout has editable elements acting as placeholders. A template is an abstract component and cannot be used for pages build; it requires a component describing the editable elements content.

### Widget
A primitive component that has only layout file therefore does not require a separated directory. For example a select with options initialed and reused in multiple pages.