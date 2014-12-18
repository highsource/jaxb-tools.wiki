# Logging with SLF4j

Since `0.12.3` the plugin provides the static [SLF4J](http://www.slf4j.org/) binding. This will allow JAXB plugins to use the SLF4J logging facade. Loging messages will be forwarded to the Maven plugin log.

You can remove the SLF4J binding to the Maven log by overriding the default binding with the `0.0.0` version using plugin dependencies:

```xml
<plugin>
	<groupId>org.jvnet.jaxb2.maven2</groupId>
	<artifactId>maven-jaxb2-plugin</artifactId>
	<dependencies>
		<dependency>
			<groupId>org.jvnet.jaxb2.maven2</groupId>
			<artifactId>maven-jaxb2-plugin-slf4j-binding</artifactId>
			<version>0.0.0</version>
		</dependency>
	</dependencies>
</plugin>
```