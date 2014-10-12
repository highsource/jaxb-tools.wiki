## Sample Projects ##

TBD What are sample projects?

Available sample projects:

* [[Basic project|Sample Basic Project]]
* [[Compiling DTD|Sample DTD Project]]
* [[Using JAXB plugins|Sample Project Using JAXB Plugins]]
* [[Using episodes|Sample Project Using Episodes]] (also known as [separate schema compilation](https://weblogs.java.net/blog/kohsuke/archive/2006/09/separate_compil.html))
* [[Using catalogs|Sample Project Using Catalogs]]
* [[Modular schema compilation|Sample Modular Schema Compilation Project]]

### How to use sample projects? ###

* Download a `zip` file of the sample project from [releases](https://github.com/highsource/maven-jaxb2-plugin/releases).
* Unzip.
* `mvn clean install`
* Study `pom.xml` files for implementation details.

### How not to use sample projects? ###

> This is a warning.

If you just want to run a sample project to see how certain aspect of the schema compilation works, follow the instructions above.
That is, download, unzip, run Maven, study `pom.xml`s. *Do not* checkout/build the [`samples`](https://github.com/highsource/maven-jaxb2-plugin/tree/master/samples)
modules, this is most probably *not* what you expect. These modules only prepare and test `zip`s of sample projects,
this is probably *not* what you wanted.
