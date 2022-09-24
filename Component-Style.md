[Component layout](#html-layout) file defines overall structure but the actual dimensions and positions of constituent graphical elements is described into separator CSS file.

For pure separation of concerns and avoiding styles conflict, WOOD does not allow to include visual (aspect) CSS styles into component style file. These rules should be managed by theme styles, global per application.

### Responsive Design
WOOD style files supports [variants](File-Variants) for media queries used to adapt component layout to the screen sizes, technique known as [responsive design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design).

A style file can have variant, for example, `template/page/page_w1200.csss`. When processed, content from that file is appended to base `template/page/page.css` in a media query block. Both file variant and media query expression are defined on [project descriptor](Project#media-queries).

- template/page/page.css
```css
body {
	width: 1000px;
}
```

- template/page/page_w1200.csss 
```css
body {
	width: 600px;
}
```

Resulting style file will merge both base and variant style files with media query prefix for styles from variant. The exact expression used for media query is defined into [project media queries](Project#media-queries) section, in example `max-width:1200px`, and always uses `screen` media type.

```css
body {
	width: 1000px;
}

@media screen and (max-width:1200px) {
body {
	width: 600px;
}
}
```

For details see [Responsive Design](Responsive-Design).

### CSS Variables
CSS variables, also knows as [custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties), are supported by component layout styles. Usually variables are declared on _var.css_ file from [project theme](Project#theme-styles) directory on `:root` pseudo-class. Its probably a good idea to keep variables grouped by types.

- theme/var.css
```css
/** dimensions */
:root {
	--bar-height: 3rem;
	...
}

/** font sizes */
:root {
	--font-size: 15px;
	...
}

/** colors */
:root {
	--danger-color: #d94d48;
	...
}
```

CSS variables can be referred only from CSS style files, with standard syntax `var(--variable)` and is text replaced by browser.

- template/page/page.css
```css
.top-menu {
	height: var(--bar-height);
}
```
