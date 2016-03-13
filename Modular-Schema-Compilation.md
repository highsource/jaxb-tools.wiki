TBD

My [`maven-jaxb2-plugin`][1] supports [separate schema compilation][2].

How to do this:

* Add your artifact `a` as episode.
* If `a.xsd` is imported into `b.xsd`, you have to make this schema available to JAXB when compiling `b`:
  * One way to do this is to extract `a.xsd` from the artifact `a` using Maven dependency plugin, for instance.
  * Another way would be to use a catalog file to rewrite the location of `a.xsd` into the artifact `a`

See [this test project][3] for example.

The project [`a`][4] is totally unspectacular. Just compiles the schema `a.xsd`.

The project [`b`][5] is more interesting. Let's take a look.

[`pom.xml`][6]:

			<plugin>
				<groupId>org.jvnet.jaxb2.maven2</groupId>
				<artifactId>maven-jaxb2-plugin</artifactId>
				<configuration>
					<catalog>src/main/resources/catalog.cat</catalog>
					<episodes>
						<episode>
							<groupId>org.jvnet.jaxb2.maven2</groupId>
							<artifactId>maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a</artifactId>
						</episode>
					</episodes>
				</configuration>
			</plugin>

The configuration says use the artifact `a` as episode. So when JAXB/XJC meets classes compiled in `a`, it will reuse them instead of generating new ones.

By the way, you can use the [`useDependenciesAsEpisodes`][7] instead of configuring individual episodes. In this case all the dependencies will be treated as episodes which is very convenient (less configuration).

The configuration also says to use [the catalog file][8]:

    REWRITE_SYSTEM "http://www.ab.org" "maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!"

This instructs JAXB/XJC to rewrite all schema URLs starting with `http://www.ab.org` to start with  `maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!` instead. The latter will be processed by the `maven-jaxb2-plugin` and finally resolved to the resource in `a`.

Let's take a closer look. The schema [`b.xsd`][9] [imports `http://www.ab.org/a.xsd`][10]:

    <import namespace="urn:a" schemaLocation="http://www.ab.org/a.xsd"/>

This will be rewritten to `maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!/a.xsd` which will be resolved to the `a.xsd` inside the JAR of the project `a`. So, finally, JAXB/XJC will be able to read this schema from the `a`'s JAR artifact.

You can also use `PUBLIC` instead of `REWRITE_SYSTEM` to reference `a.xsd` per namespace URI instead of schema location (which is logically better):

    PUBLIC "urn:a" "maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!/a.xsd"

However there's a [bug in JAXB/XJC][11] this does not work if you have `schemaLocation` in your `xs:import`.

This would work at the moment:

```
<xsd:import namespace="urn:a"/>
```

This won't work at the moment:

```
<xsd:import namespace="urn:a" schemaLocation="a.xsd"/>
```

I've sent Oracle a [pull request][12] which fixes that but it's not applied yet.

The explanation above applies to the [`maven-jaxb2-plugin`][13] and works in versions [0.10.0][14] and higher.

Your original question is about [`jaxb2-maven-plugin`][15] from Codehaus which is a different Maven plugin. This plugin does not have all the features I've described above, but at least episodes should work via [arguments][16]. [Catalogs][17] must also work, but I believe, `jaxb2-maven-plugin` does not support resolving schemas in Maven artifacts. You can use the `maven-dependency-plugin` to extract `a.xsd` from artifact `a` instead.


SO disclaimer: I am the author of the `maven-jaxb2-plugin`.

Note for reviewers: it is NOT my intention here to push/advertise my plugin, I just want to provide a solution to the asked question. And it appears that my project offers the best/most elegant and full solution.


  [1]: http://confluence.highsource.org/display/MJIIP/User+Guide
  [2]: http://confluence.highsource.org/display/MJIIP/User+Guide#UserGuide-Separateschemacompilation
  [3]: https://github.com/highsource/maven-jaxb2-plugin/tree/master/tests/MAVEN_JAXB2_PLUGIN-82
  [4]: https://github.com/highsource/maven-jaxb2-plugin/tree/master/tests/MAVEN_JAXB2_PLUGIN-82/a
  [5]: https://github.com/highsource/maven-jaxb2-plugin/tree/master/tests/MAVEN_JAXB2_PLUGIN-82/b
  [6]: https://github.com/highsource/maven-jaxb2-plugin/blob/master/tests/MAVEN_JAXB2_PLUGIN-82/b/pom.xml#L28-L34
  [7]: http://confluence.highsource.org/display/MJIIP/User+Guide#UserGuide-Separateschemacompilation
  [8]: https://github.com/highsource/maven-jaxb2-plugin/blob/master/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/catalog.cat#L5
  [9]: https://github.com/highsource/maven-jaxb2-plugin/blob/master/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/b.xsd
  [10]: https://github.com/highsource/maven-jaxb2-plugin/blob/master/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/b.xsd#L8
  [11]: https://java.net/jira/browse/JAXB-942
  [12]: https://github.com/gf-metro/jaxb/pull/8
  [13]: https://github.com/highsource/maven-jaxb2-plugin
  [14]: https://github.com/highsource/maven-jaxb2-plugin/releases/tag/0.10.0
  [15]: http://mojo.codehaus.org/jaxb2-maven-plugin/
  [16]: http://mojo.codehaus.org/jaxb2-maven-plugin/xjc-mojo.html#arguments
  [17]: http://mojo.codehaus.org/jaxb2-maven-plugin/xjc-mojo.html#catalog