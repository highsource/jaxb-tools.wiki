<p><a href="https://web.archive.org/web/20150906235528/http://wiki.glassfish.java.net/Wiki.jsp?page=Hyperjaxb3ReferenceCustomizations" class="external-link" rel="nofollow">http://wiki.glassfish.java.net/Wiki.jsp?page=Hyperjaxb3ReferenceCustomizations</a></p>

<h1 id="CustomizationGuide-Introduction">Introduction</h1>

<p>There is no "one and only true" object-relational mapping for your classes. There are many ways to express object constructs, properties and associations relationally.</p>

<p>By default, Hyperjaxb3 does its best to generate the most suitable and reasonable mappings. However, Hyperjaxb3 also allows you to influence the generated object-relational mappings or annotations using the <em>constomization elements</em>.</p>

<h1 id="CustomizationGuide-Customizationbasics">Customization basics</h1>

<p>Hyperjaxb3 customization elements are essentially XML elements in the Hyperjaxb3 customization namespace associated with target XML Schema constructs (complex types, elements, the schema itself and so on). This association can be done directly in the schema file or alternatively in external binding files.</p>

<p>When Hyperjaxb3 processes schema constructs, it detects the associated customization elements and use the provided information to customize the generated mappings.</p>

<h2 id="CustomizationGuide-Customizinginschemaandinbindingfiles">Customizing in schema and in binding files</h2>

<p>As mentioned before, customization elements can be provided directly in schema or in external binding files. In both cases you'll need to define customization namespaces:</p>

<ul>
	<li><code>xmlns:hj="http://hyperjaxb3.jvnet.org/ejb/schemas/customizations"</code></li>
	<li><code>xmlns:orm="http://java.sun.com/xml/ns/persistence/orm"</code></li>
</ul>


<p>This is done by adding the appropriate prefixes (<code>hj</code> and <code>orm</code> for the declarations above) to the <code>jaxb:extensionBindingPrefixes</code> attribute.</p>

<p>In you customize in schema, this will look as follows:</p>

**src/main/resources/schema.xsd**

```xml
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  xmlns:jaxb="http://java.sun.com/xml/ns/jaxb"
  xmlns:hj="http://hyperjaxb3.jvnet.org/ejb/schemas/customizations"
  xmlns:orm="http://java.sun.com/xml/ns/persistence/orm"
  jaxb:extensionBindingPrefixes="hj orm">
  <!-- ... -->
</xsd:schema>
```

If you're customizing in an external binding file

**src/main/resources/bindings.xjb**

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<jaxb:bindings
    version="2.1"
    xmlns:jaxb="http://java.sun.com/xml/ns/jaxb"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:hj="http://hyperjaxb3.jvnet.org/ejb/schemas/customizations"
    xmlns:orm="http://java.sun.com/xml/ns/persistence/orm"
    jaxb:extensionBindingPrefixes="hj orm">
 
    <jaxb:bindings schemaLocation="schema.xsd" node="/xs:schema">
        <!-- ... -->
    </jaxb:bindings>
</jaxb:bindings>
```

<p>Note that in the declaration above the inner <code>jaxb:bindings</code> element is associated with the target schema located in <code>src/main/resources/schema.xsd</code> (schema location <code>schema.xsd</code> relative to the binding file <code>src/main/resources/bindings.xjb</code>).</p>

<p>If you want to define customization elements directly in schema, just include them into <code>xsd:annotation/xsd:appinfo</code> elements into the target construct. The following example associates the <code>hj:basic</code> customization element with <code>productName</code> element of the <code>Items</code> complex type:</p>

```xml
<xsd:complexType name="Items">
  <!-- ... -->
    <xsd:element name="productName" type="xsd:string">
      <xsd:annotation>
        <xsd:appinfo>
          <hj:basic>
            <orm:column length="1024"/>
          </hj:basic>
        </xsd:appinfo>
      </xsd:annotation>
    </xsd:element>
  <!-- ... -->
</xsd:complexType>
```

<p>On the Java side the customization above is applied to the <code>productName</code> field of the <code>Items</code> class. The <code>hj:basic/orm:column/@length="1024"</code> element instructs Hyperjaxb3 to generate the following property annotation:</p>

```java
@Basic
@Column(name = "PRODUCTNAME", length = 1024)
public String getProductName() {
        return productName;
}
```

<p>As the result, the <code>PRODUCTNAME</code> column of the <code>ITEMS</code> database table will have the length of 1024.</p>

<p>If you prefer to customize in external binding files, you'll have to associate customization elements with target constructs using XPath expressions in <code>jaxb:bindings/@node</code> attribute:</p>

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<jaxb:bindings
    version="2.1"
    xmlns:jaxb="http://java.sun.com/xml/ns/jaxb"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:hj="http://hyperjaxb3.jvnet.org/ejb/schemas/customizations"
    xmlns:orm="http://java.sun.com/xml/ns/persistence/orm"
    jaxb:extensionBindingPrefixes="hj orm">
 
    <jaxb:bindings schemaLocation="schema.xsd" node="/xs:schema">
        <jaxb:bindings node="xs:complexType[@name='Items']//xsd:element[@name='productName']">
            <hj:basic>
                <orm:column length="1024"/>
            </hj:basic>
        </jaxb:bindings>
    </jaxb:bindings>
</jaxb:bindings>
```

<p>In this example, outer <code>jaxb:bindings</code> element is associated with the <code>xs:schema</code> element of the <code>schema.xsd</code> schema. Inner <code>jaxb:bindings</code> element is associated with the <code>productName</code> element of the <code>Items</code> complex type defined in this schema. This customization is actually the same as the in-schema customization demonstrated earlier.</p>

<h2 id="CustomizationGuide-Hyperjaxb3customizationsandJPAORMmappingelements">Hyperjaxb3 customizations and JPA ORM mapping elements</h2>

<p>Hyperjaxb3 customization elements are defined in the XML schema which can be found <a href="https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/customizations.xsd">here</a>. This schema is based on the <a href="https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/orm/orm_3_1.xsd">XML schema for JPA persistence object-relational mapping</a>. In fact, most of the Hyperjaxb3 customization elements are slightly extended or slightly modified elements of the JPA ORM schema. For instance, <code>hj:basic</code> element we've seen in examples above is a modification of the <code>orm:basic</code> element. Main difference between Hyperjaxb3 elements and ORM elements is that Hyperjaxb3 elements like <code>hj:basic</code>, <code>hj:one-to-many</code> do not specify the target field or property name.</p>

<p>The fact that Hyperjaxb3 elements are based on JPA ORM elements may help you to understand, which customizations you need to define for Hyperjaxb3 in order to get some specific result. I'll illustrate this with the following example.</p>

<p>Per default Hyperjaxb3 maps 1:M relationships as one-to-many associations using a join table. Consider the following schema fragment:</p>

```xml
<xs:complexType name="one">
    <xs:sequence>
        <!-- ... -->
        <xs:element name="one-to-many" type="test:two" minOccurs="0" maxOccurs="unbounded"/>
        <!-- ... -->
    </xs:sequence>
</xs:complexType>
```

This will be represented by the following JPA annotations:

```java
@OneToMany(targetEntity = ....Two.class, cascade = {
    CascadeType.ALL
})
@JoinTable(name = "ONE_ONETOMANY_TWO", joinColumns = {
    @JoinColumn(name = "PARENT_ONE_ID")
}, inverseJoinColumns = {
    @JoinColumn(name = "CHILD_TWO_ID")
})
public List<....Two> getOneToManyDefault() { ... }
```

The corresponding JPA mapping in XML will look as follows:

```xml
<orm:one-to-many name="oneToMany">
    <orm:join-table name="ONE_ONETOMANY_TWO">
        <orm:join-column name="PARENT_ONE_ID"/>
        <orm:inverse-join-column name="CHILD_TWO_ID"/>
    </orm:join-table>
</orm:one-to-many>
```

Now, assume you want 1:M join to be implemented via a join column (instead of a join table). If you were to define your JPA mapping in XML, you'd write something like:

```xml
<orm:one-to-many name="oneToMany">
    <orm:join-column name="ONE_TO_MANY_ONE_ID"/>
</orm:one-to-many>
```

To corresponding customization will look as follows:

```xml
<hj:one-to-many>
    <orm:join-column name="ONE_TO_MANY_ONE_ID"/>
</hj:one-to-many>
```

And the generated annotations will be:

```java
@OneToMany(targetEntity = ....Two.class, cascade = {
    CascadeType.ALL
})
@JoinColumn(name = "ONE_TO_MANY_ONE_ID")
public List<....Two> getOneToMany() { ... }
```

> It is not necessary to provide the name of the join column. If you omit it, Hyperjaxb3 will generate it for you.

I'd like to mention that this guide will not cover the details of JPA ORM schema. Please consult the [[JPA specification|HyperJAXB3 JPA]] or check comments in this [schema](https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/orm/orm_3_1.xsd) for more information.

<h1 id="CustomizationGuide-Customizingclasses">Customizing classes</h1>

<p>In order to customize a class you need to associate your customization with the appropriate XML schema construct which produces the class. Typically it is the complex type from which the class is derived. Here's a couple of examples.</p>

<p>Customizing complex type directly in schema:</p>

```xml
<xs:complexType name="four">
    <xs:annotation>
        <xs:appinfo>
            <hj:entity>
                <orm:sequence-generator name="another-four-sequence" sequence-name="ANOTHER_FOUR_SEQ"/>
            </hj:entity> 
        </xs:appinfo>
    </xs:annotation>
    <!-- ... ->
<xs:complexType>
```

<p>Customizing an anonymous complex type using external bindings:</p>

**Fragment of bindings.xjb**

```xml
<jaxb:bindings schemaLocation="po.xsd" node="/xs:schema">
    <jaxb:bindings node="xs:complexType[@name='Items']//xs:complexType">
        <hj:entity>
            <orm:table name="item"/>
        </hj:entity>
    </jaxb:bindings>
</jaxb:bindings>
```

**Fragment of po.xsd**

```xml
<xsd:complexType name="Items">
    <xsd:sequence>
        <xsd:element name="item" minOccurs="0" maxOccurs="unbounded">
            <!-- Below is the customized complex type -->
            <xsd:complexType><!-- ... --></xsd:complexType>
        </xsd:element>
    </xsd:sequence>
</xsd:complexType>
```

<p>Hyperjaxb3 supports the following customization elements for classes:</p>
<ul>
	<li><a href="#CustomizationGuide-Ignoringclasses"><code>hj:ignored</code></a> - ignores the class;</li>
	<li><a href="#CustomizationGuide-Customizingentity"><code>hj:enity</code></a> - maps class as entity (default), customizes the entity mapping;</li>
	<li><a href="#CustomizationGuide-Customizingmappedsuperclass"><code>hj:mapped-superclass</code></a> - maps class as mapped superclass, customizes the mapped superclass mapping;</li>
	<li><a href="#CustomizationGuide-Customizingembeddableclasses"><code>hj:embeddable</code></a> - maps class as embeddable, customizes the embeddable mapping.</li>
</ul>

<p>Please note that these four customization options are mutually exclusive.</p>

<h2 id="CustomizationGuide-Ignoringclasses">Ignoring classes</h2>

<p>The <strong><code>hj:ignored</code></strong> element instructs Hyperjaxb3 not to map a certain class. Ignoring a class has the following consequences:</p>
<ul>
	<li>No annotations or mappings will be generated for the ignored class as well as its subclasses.</li>
	<li>All properties and associations referencing this class will be made transient.</li>
</ul>


<h2 id="CustomizationGuide-Customizingentity">Customizing entity</h2>

<p>By default, Hyperjaxb3 maps schema-derived classes as entities (unless otherwise specified by customizations). The <strong><code>hj:entity</code></strong> element customizes the generated entity mapping. </p>

<p>One of the most frequent usages of <code>hj:entity</code> customization is to customize table name for the entity:</p>

```xml
<hj:entity>
    <orm:table name="MY_ENTITY_TBL"/>
</hj:entity>
```

<p>Here's how you override the inheritance strategy:</p>

```xml
<xs:complexType name="MyComplexType">
    <xs:annotation>
        <xs:appinfo>
            <hj:entity>
                <orm:inheritance strategy="TABLE_PER_CLASS"/>
            </hj:entity>
        </xs:appinfo>
    </xs:annotation>
    <xs:sequence> ... </xs:sequence>
</xs:complexType>
```

<h2 id="CustomizationGuide-Cutomizingmappedsuperclass">Cutomizing mapped superclass</h2>

<p>In JPA, an entity may inherit from a superclass that provides persistent entity state and mapping information, but which is not itself an entity.</p>

<p>The <strong><code>hj:mapped-superclass</code></strong> element allows you to map a schema-derived class as such  "mapped superclass" instead of entity.</p>

<h2 id="CustomizationGuide-Customizingembeddableclasses">Customizing embeddable classes</h2>

<p>JPA defines a notion of <em>embeddable</em> class:</p>

> An entity may use other fine-grained classes to represent entity state. Instances of these classes, unlike entity instances themselves, do not have persistent identity. Instead, they exist only as embedded objects of the entity to which they belong.

<p>If this notion better represents the semantics of your schema-derived class, you can map it as embeddable class using the <strong><code>hj:embeddable</code></strong> element.</p>

<h1 id="CustomizationGuide-Customizingpropertiesandassociations">Customizing properties and associations</h1>

<p>In order to customize a schema-derived property you need to associate your annotation with the appropriate XML schema construct. This is typically <code>xs:element</code> or <code>xs:attribute</code> declaration.</p>

<p>Supported customization elements for properties or associations are:</p>
<ul>
	<li><a href="#CustomizationGuide-Selectingtheidentifierproperty"><code>hj:id</code></a> - marks an existing property as identifier property;</li>
	<li><a href="#CustomizationGuide-Selectingtheversionproperty"><code>hj:version</code></a> - marks an existing property as version property;</li>
	<li><a href="#CustomizationGuide-Customizingthebasicproperty"><code>hj:basic</code></a> - customizes the basic property;</li>
	<li><a href="#CustomizationGuide-Customizingthemany-to-oneproperty"><code>hj:many-to-one</code></a> - maps X:1 property as many-to-one (default strategy), customizes the many-to-one mapping;</li>
	<li><a href="#CustomizationGuide-Customizingtheone-to-oneproperty"><code>hj:one-to-one</code></a> - maps X:1 property as one-to-one, customizes the one-to-one mapping;</li>
	<li><a href="#CustomizationGuide-Customizingtheone-to-manyproperty"><code>hj:one-to-many</code></a> - maps X:M property as one-to-many (default strategy), customizes the one-to-many mapping;</li>
	<li><a href="#CustomizationGuide-Customizingthemany-to-manyproperty"><code>hj:many-to-many</code></a> - maps X:M property as many-to-many, customizes the many-to-many mapping;</li>
	<li><a href="#CustomizationGuide-Customizingtheembeddedproperty"><code>hj:embedded</code></a> - maps the property as embedded, customizes the embedded mapping.</li>
	<li><a href="#CustomizationGuide-Customizingthegeneratedidentifierproperty"><code>hj:generated-id</code></a> - customizes the generated identifier property.</li>
	<li><a href="#CustomizationGuide-Customizingthegeneratedversionproperty"><code>hj:generated-version</code></a> - instructs Hyperjaxb3 to generate a version property an customizes it.</li>
	<li><a href="#CustomizationGuide-Customizinggeneratedproperties"><code>hj:generated-property</code></a> - customizes artificially generated properties.</li>
</ul>


<h2 id="CustomizationGuide-Selectingtheidentifierproperty">Selecting the identifier property</h2>

<p>In JPA, every entity must have a primary key. With Hyperjaxb3, you have two options for the primary key: either let Hyperjaxb3 generate a default identifier property for you or mark one of existing properties as identifier property using the <strong><code>hj:id</code></strong> customization element.</p>

<p>In the following example I've selected an existing element <code>id</code> as identifier property, customized column name and the value generation strategy:</p>

```xml
<xs:complexType name="myType">
    <xs:sequence>
        <!-- ... -->
        <xs:element name="id" type="xs:int" minOccurs="0">
            <xs:annotation>
                <xs:appinfo>
                    <hj:id>
                        <orm:column name="MY_ID"/>
                        <orm:generated-value strategy="SEQUENCE" generator="my-sequence"/>
                        <orm:sequence-generator name="my-sequence" sequence-name="MY_SEQ"/>
                    </hj:id> 
                </xs:appinfo>
            </xs:annotation>
        </xs:element>
        <!-- ... -->
    </xs:sequence>
</xs:complexType>
```

<p>The following customization would surely work as well:</p>

```xml
<xs:element name="id" type="xs:int" minOccurs="0">
    <xs:annotation>
        <xs:appinfo>
            <hj:id/>
        </xs:appinfo>
    </xs:annotation>
</xs:element>
```

<h2 id="CustomizationGuide-Selectingtheversionproperty">Selecting the version property</h2>

<p>Similar to marking an existing property as identifier, you may mark an existing property as <em>version property</em> which can be used by persistence provider to perform optimistic locking. Use <strong><code>hj:version</code></strong> customization element for this purpose:</p>

```xml
<xs:complexType name="myType">
    <xs:sequence>
        <!-- ... -->
        <xs:element name="lastModified" type="xs:dateTime">
            <xs:annotation>
                <xs:appinfo>
                    <hj:version/>
                </xs:appinfo>
            </xs:annotation>
        </xs:element>
        <!-- ... -->
    </xs:sequence>
</xs:complexType>
```

> Use the nested `orm:column` element to customize the database column that version property will be mapped to:
> ```xml
> <hj:version>
>    <orm:column name="MY_VERSION"/>
> </hj:version>
> ```

<h2 id="CustomizationGuide-Customizingthebasicproperty">Customizing the basic property</h2>

<h3 id="CustomizationGuide-Customizingthebasicenumeratedproperty">Customizing the basic enumerated property</h3>

<p>Hyperjaxb3 automatically detects enumerated properties an generates the appropriate @Basic/@Enumerated annotation.</p>

<p>By default, JPA maps enums as strings or integers. You can select enumerated type using <code>hj:basic/orm:enumerated</code> element. </p>

```xml
<hj:basic>
    <orm:enumerated>ORDINAL</orm:enumerated>
</hj:basic>
```

<p>Hyperjaxb3 uses <code>STRING</code> enumerated type per default.</p>

<p>Apart from the default <code>ORDINAL</code>/<code>STRING</code> mappings, Hyperjaxb3 can also map enums by value. Use <code>hj:basic/hj:enumerated-value</code> customization element for this option: </p>

```xml
<hj:basic>
    <hj:enumerated-value/>
</hj:basic>
```

<p>In this case Hyperjaxb3 will generate an additional property which exposes the value of the enum. Generated wrapped property will be persisted, core property will be made transient.</p>

```java
protected Issue143BType issue143B;
 
 
@Transient
public Issue143BType getIssue143B() {
    return issue143B;
}
 
public void setIssue143B(Issue143BType value) {
    this.issue143B = value;
}
 
@Basic
@Column(name = "ISSUE143BITEM", precision = 1, scale = 2)
public Double getIssue143BItem() {
    return ((this.getIssue143B() == null)?null:this.getIssue143B().value());
}
 
public void setIssue143BItem(Double target) {
    setIssue143B(((target == null)?null:Issue143BType.fromValue(target)));
}
```

> Please see [tests/enum](https://github.com/highsource/jaxb-tools/tree/master/hyperjaxb/ejb/tests/enum) project for examples of enum customizations.

<h2 id="CustomizationGuide-Customizingthemany-to-oneproperty">Customizing the many-to-one property</h2>

<h2 id="CustomizationGuide-Customizingtheone-to-oneproperty">Customizing the one-to-one property</h2>

<h2 id="CustomizationGuide-Customizingtheone-to-manyproperty">Customizing the one-to-many property</h2>

<h3 id="CustomizationGuide-Ordercolumnforone-to-manyproperty">Order column for one-to-many property </h3>

<p>With JPA 2 you can add an order column:</p>

```xml
<xsd:element name="person" type="personType" minOccurs="0" maxOccurs="unbounded">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:one-to-many>
                <orm:order-column/>
            </hj:one-to-many>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

<p>You can customize <code>name</code>, <code>nullable</code>, <code>insertable</code>, <code>updatable</code> and <code>column-definition</code>. If you don't provide the <code>name</code>, it will be generated for you:</p>

```java
@OneToMany ...
@OrderColumn(name = "PERSON_ORDER")
public List<PersonType> getPerson() { ... }
```

<h2 id="CustomizationGuide-Customizingthemany-to-manyproperty">Customizing the many-to-many property</h2>

<h3 id="CustomizationGuide-Ordercolumnformany-to-manyproperty">Order column for many-to-many property </h3>

<p>With JPA 2 you can add an order column:</p>

```xml
<xsd:element name="persion" type="personType" minOccurs="0" maxOccurs="unbounded">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:many-to-many>
                <orm:order-column/>
            </hj:many-to-many>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

<p>See <a href="#CustomizationGuide-Ordercolumnforone-to-manyproperty">Order column for one-to-many property</a> - it works exactly the same for many-to-many properties.</p>

<h2 id="CustomizationGuide-Customizingtheembeddedproperty">Customizing the embedded property</h2>

<h2 id="CustomizationGuide-Customizingthegeneratedidentifierproperty">Customizing the generated identifier property</h2>

<p>In some cases Hyperjaxb3 has to generate an identifier property for the entity. You may use the <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-id.html"><code>hj:generated-id</code></a> customization element to customize this property:</p>

```
<xs:complexType name="three">
    <xs:annotation>
        <xs:appinfo>
            <hj:generated-id name="ThreeId" attributeName="test:tid" transient="false"/>
        </xs:appinfo>
    </xs:annotation>
    <!-- ... -->
</xs:complexType>
```

<p>The <code>hj:generated-id</code> customization element has a number of settings like Java type and XML Schema type of the generated id property, its name (in Java) an attribute (in XML) and so on (see <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-id.html" class="external-link" rel="nofollow">Xsddoc on <code>hj:generated-id</code></a> for details).</p>

<p>One of the most important things worth mentioning here is the <code>transient</code> attribute. It is <code>false</code> by default which means that identifier property will appear as an attribute in XML. You may set it to <code>false</code> - in this case identifier property will be generated as <code>@XmlTransient</code> and will not appear in your XML.</p>

<p>Since 0.5.7 you can use the <code>hj:generated-id</code> customization on mapped superclasses. This will force generation of the identifier property on the mapped superclass.</p>

<h2 id="CustomizationGuide-Customizingthegeneratedversionproperty">Customizing the generated version property</h2>

<p>By default Hyperjaxb3 does not generate artificial version properties. You can, however, generate a version property by customizing your type with <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-version.html" class="external-link" rel="nofollow"><code>hj:generated-version</code></a> element:</p>

```xml
<xs:complexType name="MyType">
    <xs:annotation>
        <xs:appinfo>
            <hj:generated-version name="Version" attributeName="test:version" transient="false"/>
        </xs:appinfo>
    </xs:annotation>
    <!-- ... -->
</xs:complexType>
```

<p>See also:</p>
<ul>
	<li><a href="#CustomizationGuide-Customizingthedefaultgeneratedversionproperty">Customizing the default generated version property</a></li>
</ul>


<p>Since 0.5.7 you can use the <code>hj:generated-version</code> customization on mapped superclasses. This will force generation of the version property on the mapped superclass.</p>

<h2 id="CustomizationGuide-Customizinggeneratedproperties">Customizing generated properties</h2>

<p>Apart from identifier and version, in certain cases Hyperjaxb3 may have to generate additional properties. For instance, consider a construct like:</p>

```xml
<xsd:any namespace="##other" processContents="strict" minOccurs="0" maxOccurs="1"/>
```

<p>Since this "any" property can't be persisted directly with JPA, Hyperjaxb3 will generate an additiona wrapping property. The <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-property.html" class="external-link" rel="nofollow"><code>hj:generated-property</code></a> customization element allows you to customize this generated property. For instance, you can customize the name of the generated property:</p>

```xml
<xs:element name="any" type="xs:anyType">
    <hj:generated-property propertyName="Anything"/>
</xs:element>
```

<p>Produces:</p>

```java
@XmlElement(required = true)
protected Object any;
 
@Transient
public Object getAny() { ... }
 
public void setAny(Object value) { ... }
 
@Basic
@Column(name = "ANYTHING")
public String getAnything() { ... }
public void setAnything(String target) { ... }
```

<p>The <code>hj:generated-property</code> element can be specified in the bindings of the originating property (as shown above) or in the bindings of the class. In this case you must provide specify the name of the originating property in the <code>name</code> attribute:</p>

```xml
<xsd:complexType name="....">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:generated-property name="Any" propertyName="Anything">
                <!-- ... -->
            </hj:generated-property>
        </xsd:appinfo>
    </xsd:annotation>
    <xsd:sequence>
        <!--
         ! Schema-derived property named "Any" with be accompanied
         ! by a generated wrapping property named "Anything" (see above)
         !-->
        <xsd:any namespace="##other" processContents="strict" minOccurs="0" maxOccurs="1"/>
    </xsd:sequence>
</xsd:complexType>
```

> As of 2.1.13, JAXB RI [seems to have a problem](https://github.com/eclipse-ee4j/jaxb-ri/issues/773) processing customizations for xsd:any. You can only customize such properties via the parent class as shown above.

<p>Contents of the <code>hj:generated-property</code> will be used as customizations for the wrapping property. For instance, you could customize the mapping of the generated property:</p>

```xml
<xsd:element name="any" type="xsd:anyType">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:generated-property propertyName="Anything">
                <hj:basic merged="false">
                    <orm:column name="EVERYTHING" length="3000"/>
                </hj:basic>
            </hj:generated-property>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

<h1 id="CustomizationGuide-Customizingdefaultmappings">Customizing default mappings</h1>

<h2 id="CustomizationGuide-Customizingdefaultmappings-Introduction">Customizing default mappings - Introduction</h2>

<p>Although Hyperjaxb3 is highly customizable, you don't actually <em>have</em> to customize. If you don't customize, Hyperjaxb3 will follow its default strategies when generating mappings. For instance default strategy for collection mapping is one-to-many with join columns, default generated identifier property will be called <code>Hjid</code> and typed as <code>long</code> and so on.</p>

<p>No matter how reasonable and good default mappings are, there may be need to override the globally - for all entities, all properties. For instance, you may want map 1:M properties using a join table (instead of the default join column). While you you can surely use the <a href="/web/20150906235528/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingtheone-to-manyproperty"><code>hj:one-to-many</code> customization</a> for each of your 1:M properties, this will require a lot of work.</p>

<p>To address such "global customization tasks" Hyperjaxb3 provides the possibility to customize default mappings. This is accomplished by customizing the schema with the <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/persistence.html" class="external-link" rel="nofollow"><code>hj:persistence</code></a> element:</p>

```xml
<jaxb:bindings schemaLocation="schema.xsd" node="/xs:schema">
    <hj:persistence>
        <hj:default-one-to-many>
            <orm:join-table/>
        </hj:default-one-to-many>
    </hj:persistence>
</jaxb:bindings>
```

<p>The <code>hj:persistence</code> element may contain a number of sub-elements which customize default mappings, applied globally. For example, you may make all generated identifier properties to be named <code>Id</code> (instead of <code>Hjid</code>):</p>

```xml
<hj:persistence>
    <hj:default-generated-id name="Id"/>
</hj:persistence>
```

> As the matter of fact, Hyperjaxb3 uses the hj:persistence element internally to define the default mappings:
> * [DefaultCustomizations.xml](https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/plugin/src/main/resources/org/jvnet/hyperjaxb3/ejb/strategy/customizing/impl/DefaultCustomizations.xml).
> 
> So when you define your hj:persistence customization, you actually override the default hj:persistence.

> You don't need to provide the complete configuration of the customization element. It is enough to define only what you need to override. Missing attrbutes and elements will be taken from default mappings.

<h3 id="CustomizationGuide-Overridingandmergingcustomizations">Overriding and merging customizations</h3>

<h2 id="CustomizationGuide-Customizingthedefaultentity">Customizing the default entity</h2>

<h2 id="CustomizationGuide-Customizingthedefaultmappedsuperclass">Customizing the default mapped superclass</h2>

<h2 id="CustomizationGuide-Customizingthedefaultembeddable">Customizing the default embeddable</h2>

<h2 id="CustomizationGuide-Customizingthedefaultidentifierproperty">Customizing the default identifier property</h2>

<h2 id="CustomizationGuide-Customizingthedefaultgeneratedidentifierproperty">Customizing the default generated identifier property</h2>

<p>See <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/generated-id.html" class="external-link" rel="nofollow"><code>hj:default-generated-id</code></a>.</p>

```xml
<hj:persistence>
    <hj:default-generated-id name="MyId" transient="true">
        <orm:column name="MY_ID"/>
    </hj:default-generated-id>
</hj:persistence>
```

<p>This will make all the generated identifier properties to be named <code>MyId</code> (instead of <code>Hjid</code>) by default. They'll be also generated transient.</p>

<h2 id="CustomizationGuide-Customizingthedefaultembeddedidentifierproperty">Customizing the default embedded identifier property</h2>

<h2 id="CustomizationGuide-Customizingthedefaultversionproperty">Customizing the default version property</h2>

<h2 id="CustomizationGuide-Customizingthedefaultgeneratedversionproperty">Customizing the default generated version property</h2>

<p>See <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/generated-version.html" class="external-link" rel="nofollow"><code>hj:default-generated-version</code></a>.</p>

<p>Example:</p>

```xml
<hj:persistence>
    <hj:default-generated-version name="Version"/>
</hj:persistence>
```

<p>This will make all the generated version properties to be named <code>Version</code> (instead of <code>Hjversion</code>) by default.</p>

<p>Note that Hyperjaxb3 will not generate version properties by default. If you want to generate version property for a certain type, use the <a href="/web/20150906235528/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthegeneratedversionproperty"><code>hj:generated-version</code></a> customization. If you want to generate version properties for all the types, set the <code>forced</code> attribute of the <code>hj:default-generated-version</code> element to <code>true</code>:</p>

```xml
<hj:persistence>
    <hj:default-generated-version forced="true"/>
</hj:persistence>
```

<h2 id="CustomizationGuide-Customizingthedefaultbasicproperty">Customizing the default basic property</h2>

<h2 id="CustomizationGuide-Customizingthedefaultto-onemapping">Customizing the default to-one mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultto-manymapping">Customizing the default to-many mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultmany-to-onemapping">Customizing the default many-to-one mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultone-to-manymapping">Customizing the default one-to-many mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultone-to-onemapping">Customizing the default one-to-one mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultmany-to-manymapping">Customizing the default many-to-many mapping</h2>

<h2 id="CustomizationGuide-Customizingthedefaultembeddedmapping">Customizing the default embedded mapping</h2>

<h1 id="CustomizationGuide-Miscellaneouscustomizations">Miscellaneous customizations</h1>

<h2 id="CustomizationGuide-CustomizingJAXBcontextpath">Customizing JAXB context path</h2>

<p><a href="/web/20150906235528/http://confluence.highsource.org/display/HJ3/Reference+-+single+page#Reference-singlepage-Generic(&quot;any&quot;-type)property">"Any"-type properties</a> need a JAXB context for marshalling/unmarshalling operations. By default the context path of this JAXB context is derived from the compiled schemas. In some cases it may not be suitable and you may want to customize the context path. In order to do it, you may use the <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/jaxb-context.html" class="external-link" rel="nofollow"><code>hj:jaxb-context</code></a> customization element:</p>

```xml
<xsd:element name="any" type="xsd:anyType">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:generated-property propertyName="Anything">
                <hj:jaxb-context contextPath="org.jvnet.hyperjaxb3.ejb.tests.po"/>
            </hj:generated-property>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

<p>Produces:</p>

```java
public static final String AnythingContextPath = "org.jvnet.hyperjaxb3.ejb.tests.po";
 
public String getAnything() {
    if (JAXBContextUtils.isMarshallable(AnythingContextPath , this.getAny())) {
        return JAXBContextUtils.marshal(AnythingContextPath , this.getAny());
    } else {
        return null;
    }
}
 
public void setAnything(String target) {
    if (target!= null) {
        setAny(JAXBContextUtils.unmarshal(AnythingContextPath , target));
    }
}
```

> You can make the context path field non-final:
> 
> ```xml
> <hj:jaxb-context ...>
>    <hj:field final="false"/>
> </hj:jaxb-context>
> ```

<h1 id="CustomizationGuide-Per-typecustomization">Per-type customization</h1>

<p>Previous sections explained how you can customize mapping generated for a certain property. A further feature of Hyperjaxb3 is the ability to customize all properties of the certain type (I mean an XML Schema type here) with one shot. This allows you to express things like "all strings must be mapped to columns of length 1000" or "properties of <code>xs:hexBinary</code> are mapped as LOBs".</p>

<p>Since single and collection properties of the same type have different mappings, per-type customizations are distinguished by cardinality. You will typically use <a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/single-property.html" class="external-link" rel="nofollow"><code>hj:default-single-property</code></a> element for single properties and <a class="unresolved" href="#"><code>hj:default-collection-property</code></a> element for collection properties.</p>

<h2 id="CustomizationGuide-Per-typecustomizationforsingleproperties">Per-type customization for single properties</h2>

<p>In order to customize certain type, define <code>hj:default-single-property</code> sub-element of <code>hj:persistence</code>:</p>

```xml
<hj:persistence>
    <hj:default-single-property type="tns:mySimpleType">
        <hj:basic>
            <orm:column scale="2" precision="1"/>
            <hj:enumerated-value/>
        </hj:basic>
    </hj:default-single-property>
</hj:persistence>
```

<p>You can even override the mappings for built-in types, for instance change the precision of <code>xsd:double</code> mapping (default is 10/20):</p>

```xml
<hj:default-single-property type="xsd:double">
    <hj:basic>
        <orm:column scale="5" precision="10"/>
    </hj:basic>
</hj:default-single-property>
```

<p>See the following project for example:</p>
<ul>
	<li><a href="https://github.com/highsource/jaxb-tools/tree/master/hyperjaxb/ejb/tests/tp">https://github.com/highsource/jaxb-tools/tree/master/hyperjaxb/ejb/tests/tp</a></li>
</ul>

> At the moment works only with simple types.

<h2 id="CustomizationGuide-Per-typecustomizationforcollectionproperties">Per-type customization for collection properties</h2>

<p><a class="unresolved" href="#">Not supported at the moment.</a></p>

<h1 id="CustomizationGuide-XMLSchemaforcustomizations">XML Schema for customizations</h1>

<p>XML Schema files for customizations can be found here:</p>

<ul>
	<li><a href="https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/customizations.xsd">customizations.xsd</a></li>
	<li><a href="https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/orm/orm_3_1.xsd">orm_3_1.xsd</a></li>
	<li><a href="https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/schemas/customizations/src/main/resources/persistence_3_0.xsd">persistence_3_0.xsd</a></li>
</ul>

<p>Xsddoc (generated documentation) for customization schema can be found here:</p>

<ul>
	<li><a href="https://web.archive.org/web/20150906235528/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/" class="external-link" rel="nofollow">Xsddoc</a></li>
</ul>