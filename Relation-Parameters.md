A reusable component, template or child component, can be designed for in place component customization. For that it defines named value placeholders using parameter references - `@param/name`. Parameter reference is text replaced by build tool and can be defined anywhere XML allows a text to appear.

```html
<h2>@param/title</h2>
```

Parent component should define values for all parameter references using `wood:param="name:value;*"` operator. This operator accepts as argument a list of parameters separated by semicolon (;). A parameter is a name, value tuplu separated by colon (:). Semicolon at the list end is optional.

## Inclusion Parameters

In example, child component has a parameter reference named _title_ used heading text content. This way section heading will be defined by parent component; is possible that may

```html
<!-- child component -->
<section class="section">
	<!-- parameter reference -->
	<h2>@param/title</h2>
	...
</section>
```

## Template Parameters

