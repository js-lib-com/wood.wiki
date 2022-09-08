A reusable component, template or child component, can be designed for in place component customization. For that it defines named value placeholders using parameter references - `@param/name`. Parent component should define values for all parameter references using `wood:param="name:value;*"` operator.



For that it can use parameter references - `@param/name`, as placeholder for text that will be defined by parent component.

Parent component declares values for parameters recognized by the reusable component.

When reuse a component or a template, target component to customize reusable component 

When reuse a component or a template is possible for parent component to customize reusable component 

In both inclusion and template relations is possible for parent to customize

In both inclusion and template relations is possible for parent to define relation parameters using `wood:param="name:value;*"` operator. This operator accepts as argument a list of parameters separated by semicolon (;). A parameter is a name, value tuplu separated by colon (:). Semicolon at the list end is optional.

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

