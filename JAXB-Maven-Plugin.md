# JAXB Maven Plugin #

Welcome to the `org.jvnet.jaxb:jaxb-maven-plugin` (former `org.jvnet.jaxb2.maven2:maven-jaxb2-plugin`), the most advanced and feature-full Maven plugin for XML Schema compilation.

This Maven plugin wraps and enhances the [JAXB](https://jaxb.java.net/) [Schema Compiler (XJC)](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/xjc.html) and allows
compiling XML Schemas (as well as WSDL, DTDs, RELAX NG) into Java classes in Maven builds.

> If you are interested in the Codehaus JAXB2 Maven Plugin (`org.codehaus.mojo:jaxb2-maven-plugin`),
> please follow [this link](http://mojo.codehaus.org/jaxb2-maven-plugin/) to the corresponding website.

## Documentation ##

* [Quick Start](#quick-start)
* [[User Guide]]
* [[Maven Documentation]] (TODO)
* [[Configuration Cheat Sheet]] (TODO)
* [[Common Pitfalls and Problems]] (TODO)
* [[Best Practices]] (TODO)
* [[FAQ]] (TODO)
* [[Sample Projects]] (TODO)
* [[Support]]
* [[License|https://github.com/highsource/jaxb-tools/blob/master/LICENSE]]

## Quick start ##

* Put your schemas (`*.xsd`) and bindings (`*.xjb`) into the `src/main/resources` folder.
* Add the plugin to your `pom.xml`:

```xml
<project ...>
  ...
  <build>
    <plugins>
      ...
      <plugin>
        <groupId>org.jvnet.jaxb</groupId>
        <artifactId>jaxb-maven-plugin</artifactId>
        <version>2.0.4</version>
        <executions>
          <execution>
            <goals>
              <goal>generate</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      ...
    </plugins>
  </build>
  ...
</project>
```
* [Configure](http://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-source-and-target.html)
your `maven-compiler-plugin` to use at least Java 8 `source` and `target` versions.

### Further resources ###

* See the sample of a [[basic project|Sample Basic Project]] for a simple project to start with
* See the [[User Guide]] for full usage information
* See the [[Configuration Cheat Sheet]] for a short reference of the configuration options
* See the [[Sample Projects]] for pre-configured ready-to-build project examples to try out and experiment with

## Disclaimer ##

This project is not developed, supported or in any other way affiliated with Apache. The `org.jvnet.jaxb:jaxb-maven-plugin` is not an Apache product (and does not pretend to be one), it is a completely independent development.

This project is also *not* developed by or affiliated with Oracle or Sun. Even if it is featured on [https://jaxb.java.net/](https://jaxb.java.net/) pages, 

**This plugin is in no way _official_ JAXB2 Maven plugin by Oracle.**

This is a completely indepentent development. [I](https://github.com/highsource) am *not* an Oracle employee.