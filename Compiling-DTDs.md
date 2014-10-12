## Compiling DTDs ##

If you want to compile DTD, change the `schemaLanguage` to `DTD` and set the appropriate `schemaIncludes`:

```xml
<configuration>
	<schemaLanguage>DTD</schemaLanguage>
	<schemaIncludes>
		<include>*.dtd</include>
	</schemaIncludes>
</configuration>
```

See the [[sample DTD project|Sample DTD Project]] for example.