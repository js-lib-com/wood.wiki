

```xml
<webapp>

	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Editor private pages</web-resource-name>
			<url-pattern>/admin/*</url-pattern>
		</web-resource-collection>
		<auth-constraint>
			<role-name>ROOT</role-name>
			<role-name>EDITOR</role-name>
		</auth-constraint>
	</security-constraint>

	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Viewer private pages</web-resource-name>
			<url-pattern>/info/*</url-pattern>
		</web-resource-collection>
		<auth-constraint>
			<role-name>VIEWER</role-name>
		</auth-constraint>
	</security-constraint>

</webapp>
```