# JAXB Plugins (former JAXB2 Basics)

JAXB Plugins is an [open source](https://github.com/highsource/jaxb-tools/blob/master/LICENSE) project, part of the JAXB Tools repository, which provides useful plugins and tools for [JAXB reference implementation](https://jaxb.java.net/).

# Documentation

## Using JAXB Plugins

* [[Using JAXB2 Basics Plugins]]

## JAXB Plugins - Available plugins

These plugins are available :
* [SimpleEquals Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-SimpleEquals-Plugin) - generates runtime-free reflection-free `equals(...)` methods.
* [SimpleHashCode Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-SimpleHashCode-Plugin) - generates runtime-free reflection-free `hashCode()` methods.
* [Equals Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Equals-Plugin) - generates reflection-free strategic `equals(...)` method.
* [HashCode Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-HashCode-Plugin) - generates reflection-free strategic `hashCode()` method.
* [ToString Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-ToString-Plugin) - generates reflection-free strategic `toString()` methods.
* [Copyable Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Copyable-Plugin) - generates reflection-free strategic `copy(...)` deep copying.
* [Mergeable Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Mergeable-Plugin) - generates reflection-free strategic `merge(...)` methods to merge data from two source objects into the given object.
* [Inheritance Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Inheritance-Plugin) - makes schema-derived classes extend certain class or implement certain interfaces.
* [Wildcard Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Wildcard-Plugin) - allows you to specify the wildcard mode for the wildcard properties.
* [AutoInheritance Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-AutoInheritance-Plugin) - makes classes derived from global elements or complex types extend or implement certain classes or interfaces automatically.
* [Setters Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Setters-Plugin) - generates setters for collections.
* [Simplify Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Simplify-Plugin) - simplifies weird properties like `aOrBOrC`.
* [EnumValue Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-EnumValue-Plugin) - makes all the generated enums implement the `EnumValue<T>` interface.
* [JAXBIndex Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-JAXBIndex-Plugin) - generated `jaxb.index` files listing schema-derived classes.
* [FixJAXB1058 Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-FixJAXB1058-Plugin) - fixes [JAXB-1058](https://github.com/eclipse-ee4j/jaxb-ri/issues/1058).

New plugins from *2.0.4* version :
* [Commons Lang Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Commons-Lang-Plugin) - generates the `toString()`, `hashCode()` and `equals()` methods using Apache commons-lang3.
* [Default Value Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Default-Value-Plugin) - modifies the JAXB code model to set default values to the schema `default` attribute.
* [Fluent API Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Fluent-API-Plugin) - support a fluent api in addition to the default (JavaBean) setter methods.
* [Namespace Prefix Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Namespace-Prefix-Plugin) - adds `javax.xml.bind.annotation.XmlNs` (for JAXB2) or `jakarta.xml.bind.annotation.XmlNs` (for JAXB 3+) annotations to `package-info.java` files
* [Value Constructor Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB2-Value-Constructor-Plugin) - generates another constructor, taking an argument for each field in the class and initialises the field with the argument value.

New plugins from *4.0.1* version :
* [Boolean Getter Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB-Boolean-Getter-Plugin) - changes getter methods for boolean from `isXXX` to `getXXX`.
* [CamelCase Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB-CamelCase-Plugin) - changes the way class names are generated to always be in CamelCase..
* [XML ElementWrapper Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB-XML-ElementWrapper-Plugin) - support `@XmlElementWrapper` collection generation (without the need of inner class).
* [Parent Pointer Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB-Parent-Pointer-Plugin) - adds a field that points to the parent object
* [Property Listener Injector Plugin](https://github.com/highsource/jaxb-tools/wiki/JAXB-Property-Listener-Injector-Plugin) - generates property change events on each `setXXX` if specified in the additional generated methods

## Credits ##

* Many thanks to **James Annesley** for his ideas and help with the [[JAXB2 SimpleEquals Plugin]] and the [[JAXB2 SimpleHashCode Plugin]].