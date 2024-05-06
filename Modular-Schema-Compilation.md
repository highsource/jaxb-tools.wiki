## Modular Schema Compilation

My [`jaxb-maven-plugin`][1] supports separate schema compilation :

If you're compiling large sets of schemas (like the OGC Schemas) you may probably want to compile the schemas separately. For instance, if you have two schemas A and B (where B imports A), you may want to compile them into _two_ artifacts `A.jar` and `B.jar` such that :
* Classes relevant to A reside in the `A.jar` artifact.
* Classes relevant to B (and those classes) reside in the `B.jar` artifact.
* The `A.jar` artifact is the dependency of the `B.jar` artifact.

This task is called the _seperate_ or _episodic_ compilation. Kohsuke described it in his blog.

JAXB Maven plugin supports episodic compilation via the following configuration parameters :
* `episode` - If true, the episode file (describing mapping of elements and types to classes for the compiled schema) will be generated.
* `episodeFile` - Target location of the episode file. By default it is `target/generated-sources/xjc/META- INF/sun-jaxb.episode` so that the episode file will appear as `META-INF/sun-jaxb.episode` in the JAR - just as XJC wants it.
* `episodes/episode` - If you want to use existing artifacts as episodes for separate compilation, configure them as `episodes/episode` elements. It is assumed that episode artifacts contain an appropriate `META-INF/sun-jaxb.episode` resource.
* `useDependenciesAsEpisodes` - Use all of the compile-scope project dependencies as episode artifacts. It is assumed that episode artifacts contain an appropriate `META-INF/sun-jaxb.episode` resource. Default is `false`. (Since version 0.8.1).

For example, consider that we've built the A schema as `com.acme.foo:a-schema:jar:1.0` artifact and want to use it as an episode when we compile the B schema. Here's how we configure it :
```xml
<project ...>
...
  <dependencies>
  ...
    <dependency>
      <groupId>com.acme.foo</groupId>
      <artifactId>a-schema</artifactId>
      <version>1.0</version>
    </dependency>
  ...
  </dependencies>
  <build>
    <defaultGoal>test</defaultGoal>
    <plugins>
      <plugin>
        <groupId>org.jvnet.jaxb</groupId>
        <artifactId>jaxb-maven-plugin</artifactId>
        <configuration>  
          <extension>true</extension>
          <useDependenciesAsEpisodes>true</useDependenciesAsEpisodes>
        </configuration>
      </plugin>
    </plugins>
  </build>
  ...
</project>
```

Alternatively you can specify episode artifacts explicitly :
```xml
<project ...>
...
  <dependencies>
  ...
    <dependency>
      <groupId>com.acme.foo</groupId>
      <artifactId>a-schema</artifactId>
      <version>1.0</version>
    </dependency>
  ...
  </dependencies>
  <build>
    <defaultGoal>test</defaultGoal>
    <plugins>
      <plugin>
        <groupId>org.jvnet.jaxb</groupId>
        <artifactId>jaxb-maven-plugin</artifactId>
        <configuration>  
          <extension>true</extension>
          <episodes>
            <episode>
              <groupId>com.acme.foo</groupId>
              <artifactId>a-schema</artifactId>
              <!-- Version is not required if the artifact is configured as dependency -->
            </episode>
          </episodes>
        </configuration>
      </plugin>
    </plugins>
  </build>
  ...
</project>
```

In this case JAXB will not generate classes for the imported A schema. The `B.jar` artifact will only contain classes relevant to the B schema.
Note that JAXB still needs to access BOTH A and B schemas during the compilation. You may use catalogs to provide alternative locations of the imported schemas.

See the [sample episode project][3] for example.

## How to do this (more explanation - original wiki article) :

* Add your artifact `a` as episode.
* If `a.xsd` is imported into `b.xsd`, you have to make this schema available to JAXB when compiling `b`:
  * One way to do this is to extract `a.xsd` from the artifact `a` using Maven dependency plugin, for instance.
  * Another way would be to use a catalog file to rewrite the location of `a.xsd` into the artifact `a`

See [this test project][3] for example.

The project [`a`][4] is totally unspectacular. Just compiles the schema `a.xsd`.

The project [`b`][5] is more interesting. Let's take a look.

[`pom.xml`][6]:
```xml
<plugin>
	<groupId>org.jvnet.jaxb</groupId>
	<artifactId>jaxb-maven-plugin</artifactId>
	<configuration>
		<catalog>src/main/resources/catalog.cat</catalog>
		<episodes>
			<episode>
				<groupId>org.jvnet.jaxb</groupId>
				<artifactId>maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a</artifactId>
			</episode>
		</episodes>
	</configuration>
</plugin>
```

The configuration says use the artifact `a` as episode. So when JAXB/XJC meets classes compiled in `a`, it will reuse them instead of generating new ones.

By the way, you can use the `useDependenciesAsEpisodes` instead of configuring individual episodes. In this case all the dependencies will be treated as episodes which is very convenient (less configuration).

The configuration also says to use [the catalog file][8]:
```
    REWRITE_SYSTEM "http://www.ab.org" "maven:org.jvnet.jaxb:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!"
```

This instructs JAXB/XJC to rewrite all schema URLs starting with `http://www.ab.org` to start with  `maven:org.jvnet.jaxb:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!` instead. The latter will be processed by the `maven-jaxb2-plugin` and finally resolved to the resource in `a`.

Let's take a closer look. The schema [`b.xsd`][9] [imports `http://www.ab.org/a.xsd`][10]:

```xml
    <import namespace="urn:a" schemaLocation="http://www.ab.org/a.xsd"/>
```

This will be rewritten to `maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!/a.xsd` which will be resolved to the `a.xsd` inside the JAR of the project `a`. So, finally, JAXB/XJC will be able to read this schema from the `a`'s JAR artifact.

You can also use `PUBLIC` instead of `REWRITE_SYSTEM` to reference `a.xsd` per namespace URI instead of schema location (which is logically better):

```
    PUBLIC "urn:a" "maven:org.jvnet.jaxb2.maven2:maven-jaxb2-plugin-tests-MAVEN_JAXB2_PLUGIN-82-a:jar::!/a.xsd"
```

However there's a [bug in JAXB/XJC][11] this does not work if you have `schemaLocation` in your `xs:import`.

This would work at the moment:

```xml
<xsd:import namespace="urn:a"/>
```

This won't work at the moment:

```xml
<xsd:import namespace="urn:a" schemaLocation="a.xsd"/>
```

I've sent Oracle a [pull request][12] which fixes that but it's not applied yet.

The explanation above applies to the [`jaxb-maven-plugin`][13] and works in versions [0.10.0][14] and higher.

Your original question is about [`jaxb2-maven-plugin`][15] from Codehaus which is a different Maven plugin. This plugin does not have all the features I've described above, but at least episodes should work via [arguments][16]. [Catalogs][17] must also work, but I believe, `jaxb2-maven-plugin` does not support resolving schemas in Maven artifacts. You can use the `maven-dependency-plugin` to extract `a.xsd` from artifact `a` instead.

SO disclaimer: I am the author of the `jaxb-maven-plugin`.

Note for reviewers: it is NOT my intention here to push/advertise my plugin, I just want to provide a solution to the asked question. And it appears that my project offers the best/most elegant and full solution.

  [1]: https://github.com/highsource/jaxb-tools/wiki/User-Guide
  [2]: http://confluence.highsource.org/display/MJIIP/User+Guide#UserGuide-Separateschemacompilation
  [3]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82
  [4]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/a
  [5]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/b
  [6]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/b/pom.xml#L21-L33
  [8]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/catalog.cat#L5
  [9]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/b.xsd
  [10]: https://github.com/highsource/jaxb-tools/tree/master/maven-plugin/tests/MAVEN_JAXB2_PLUGIN-82/b/src/main/resources/b.xsd#L8
  [11]: https://java.net/jira/browse/JAXB-942
  [12]: https://github.com/gf-metro/jaxb/pull/8
  [13]: https://github.com/highsource/jaxb-tools
  [14]: https://github.com/highsource/jaxb-tools/releases/tag/0.10.0
  [15]: http://mojo.codehaus.org/jaxb2-maven-plugin/
  [16]: http://mojo.codehaus.org/jaxb2-maven-plugin/xjc-mojo.html#arguments
  [17]: http://mojo.codehaus.org/jaxb2-maven-plugin/xjc-mojo.html#catalog