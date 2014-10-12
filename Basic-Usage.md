## Basic usage ##

Simply add the plugin with the `generate` execution goal to the build:

```xml
<build>
	<plugins>
		<plugin>
			<groupId>org.jvnet.jaxb2.maven2</groupId>
			<artifactId>maven-jaxb2-plugin</artifactId>
			<executions>
				<execution>
					<goals>
						<goal>generate</goal>
					</goals>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```

To compile the generated sources, set at `1.5` (or higher) version in `source` and `target` of the `maven-compiler-plugin`:

```xml
<build>
	<plugins>
		...
		<plugin>
			<inherited>true</inherited>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-compiler-plugin</artifactId>
			<configuration>
				<source>1.5</source>
				<target>1.5</target>
			</configuration>
		</plugin>
	</plugins>
</build>
```

See the [[sample purchase order project|Sample Purchase Order Project]] for example.

The plugin has a large number of configuration options. Please see the [[plugin documentation]] or the [[cheat sheet|Configuration Cheat Sheet]] for a complete reference.
