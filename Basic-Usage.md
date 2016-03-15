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
                                        <id>generate</id>
					<goals>
						<goal>generate</goal>
					</goals>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```

In (very) old environments you may also need to set the `maven-compiler-plugin` to [use at least `1.5` version for `source` and `target`](http://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-source-and-target.html):

```xml
<build>
	<plugins>
		...
		<plugin>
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

See the [[sample purchase order project|Sample Basic Project]] for example.

The plugin has a large number of configuration options. Please see the [[plugin documentation|Maven Documentation]] or the [[cheat sheet|Configuration Cheat Sheet]] for a complete reference.
