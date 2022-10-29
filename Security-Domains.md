Work In Progress.

---

By default all HTML pages are created into site root.

![](images/site-layout-no-security.svg)

## Security Groups

Enroll _page/console_ page component into _admin_ group.

- page/console/console.xml
```xml
<page>
    <group>admin</group>
</page>
```

Enroll _page/product_ page component into _info_ group.

- page/product/product.xml
```xml
<page>
    <group>info</group>
</page>
```

After declaring about _groups_ into page component descriptors HTML pages are created into separated directories.

![](images/site-layout-security.svg)

## Container Security

```xml
<webapp>

	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Editor pages</web-resource-name>
			<url-pattern>/admin/*</url-pattern>
		</web-resource-collection>
		<auth-constraint>
			<role-name>EDITOR</role-name>
		</auth-constraint>
	</security-constraint>

	<security-constraint>
		<web-resource-collection>
			<web-resource-name>Viewer pages</web-resource-name>
			<url-pattern>/info/*</url-pattern>
		</web-resource-collection>
		<auth-constraint>
			<role-name>VIEWER</role-name>
		</auth-constraint>
	</security-constraint>

</webapp>
```

User roles definition depends on authorization implementation. Here is an example using _tomcat-users.xml_ file. 

```xml
<tomcat-users>
	<role rolename="EDITOR"/>
	<role rolename="VIEWER"/>

	<user username="john" password="secret" roles="EDITOR" />
	<user username="jane" password="secret" roles="VIEWER" />
</tomcat-users>
```
