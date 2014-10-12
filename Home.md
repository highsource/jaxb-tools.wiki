# JAXB2 Maven Plugin #

Welcome to the `maven-jaxb2-plugin` wiki.

These pages document the `maven-jaxb2-plugin` (`org.jvnet.jaxb2.maven2:maven-jaxb2-plugin`).

> If you are interested in the Codehaus JAXB2 Maven Plugin (`org.codehaus.mojo:jaxb2-maven-plugin`),
> please follow [this link](http://mojo.codehaus.org/jaxb2-maven-plugin/) to the corresponding website.

* [Quick Start](#quick-start)
* [[User Guide]]
* [[Maven Documentation]]
* [[Configuration Cheat Sheet]]
* [[Sample Projects]]
* [[Support]]
* [[License|https://github.com/highsource/maven-jaxb2-plugin/blob/master/LICENSE]]

## Quick start ##

* Put your schemas (`*.xsd`) and bindings (`*.xjb`) into the `src/main/resources` folder.
* Add the plugin to your `pom.xml`:

```xml
<project ...>
	<build>
		<plugins>
			<plugin>
				<groupId>org.jvnet.jaxb2.maven2</groupId>
				<artifactId>maven-jaxb2-plugin</artifactId>
				<version><!-- Current version --></version>
				<executions>
					<execution>
						<goals>
							<goal>generate</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<!-- ... -->
		</plugins>
	</build>
</project>
```
* [Configure](http://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-source-and-target.html)
your `maven-compiler-plugin` to use at least Java 1.5 `source` and `target` versions.

Further resources:

* See the sample of a [[basic project|Sample Basic Project]] for a simple project to start with
* See the [[User Guide]] for full usage information
* See the [[Configuration Cheat Sheet]] for a short reference of the configuration options
* See the [[Sample Projects]] for pre-configured ready-to-build project examples to try out and experiment with