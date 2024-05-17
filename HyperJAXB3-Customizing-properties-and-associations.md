<h1 id="Customizingpropertiesandassociations-Customizingpropertiesandassociations">Customizing properties and associations</h1>

<p>In order to customize a schema-derived property you need to associate your annotation with the appropriate XML schema construct. This is typically <code>xs:element</code> or <code>xs:attribute</code> declaration.</p>

<p>Supported customization elements for properties or associations are:</p>
<ul>
	<li><a href="#Customizingpropertiesandassociations-Selectingtheidentifierproperty"><code>hj:id</code></a> - marks an existing property as identifier property;</li>
	<li><a href="#Customizingpropertiesandassociations-Selectingtheversionproperty"><code>hj:version</code></a> - marks an existing property as version property;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingthebasicproperty"><code>hj:basic</code></a> - customizes the basic property;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingthemany-to-oneproperty"><code>hj:many-to-one</code></a> - maps X:1 property as many-to-one (default strategy), customizes the many-to-one mapping;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingtheone-to-oneproperty"><code>hj:one-to-one</code></a> - maps X:1 property as one-to-one, customizes the one-to-one mapping;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingtheone-to-manyproperty"><code>hj:one-to-many</code></a> - maps X:M property as one-to-many (default strategy), customizes the one-to-many mapping;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingthemany-to-manyproperty"><code>hj:many-to-many</code></a> - maps X:M property as many-to-many, customizes the many-to-many mapping;</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingtheembeddedproperty"><code>hj:embedded</code></a> - maps the property as embedded, customizes the embedded mapping.</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingthegeneratedidentifierproperty"><code>hj:generated-id</code></a> - customizes the generated identifier property.</li>
	<li><a href="#Customizingpropertiesandassociations-Customizingthegeneratedversionproperty"><code>hj:generated-version</code></a> - instructs Hyperjaxb3 to generate a version property an customizes it.</li>
	<li><a href="#Customizingpropertiesandassociations-Customizinggeneratedproperties"><code>hj:generated-property</code></a> - customizes artificially generated properties.</li>
</ul>


<h2 id="Customizingpropertiesandassociations-Selectingtheidentifierproperty">Selecting the identifier property</h2>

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

<h2 id="Customizingpropertiesandassociations-Selectingtheversionproperty">Selecting the version property</h2>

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
> 
> ```xml
> <hj:version>
>     <orm:column name="MY_VERSION"/>
> </hj:version>
> ```

<h2 id="Customizingpropertiesandassociations-Customizingthebasicproperty">Customizing the basic property</h2>

<h3 id="Customizingpropertiesandassociations-Customizingthebasicenumeratedproperty">Customizing the basic enumerated property</h3>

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

<h2 id="Customizingpropertiesandassociations-Customizingthemany-to-oneproperty">Customizing the many-to-one property</h2>

<h2 id="Customizingpropertiesandassociations-Customizingtheone-to-oneproperty">Customizing the one-to-one property</h2>

<h2 id="Customizingpropertiesandassociations-Customizingtheone-to-manyproperty">Customizing the one-to-many property</h2>

<h3 id="Customizingpropertiesandassociations-Ordercolumnforone-to-manyproperty">Order column for one-to-many property </h3>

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

<h2 id="Customizingpropertiesandassociations-Customizingthemany-to-manyproperty">Customizing the many-to-many property</h2>

<h3 id="Customizingpropertiesandassociations-Ordercolumnformany-to-manyproperty">Order column for many-to-many property </h3>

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

<p>See <a href="#Customizingpropertiesandassociations-Ordercolumnforone-to-manyproperty">Order column for one-to-many property</a> - it works exactly the same for many-to-many properties.</p>

<h2 id="Customizingpropertiesandassociations-Customizingtheembeddedproperty">Customizing the embedded property</h2>

<h2 id="Customizingpropertiesandassociations-Customizingthegeneratedidentifierproperty">Customizing the generated identifier property</h2>

<p>In some cases Hyperjaxb3 has to generate an identifier property for the entity. You may use the <a href="https://web.archive.org/web/20150929034200/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-id.html" class="external-link" rel="nofollow"><code>hj:generated-id</code></a> customization element to customize this property:</p>

```xml
<xs:complexType name="three">
    <xs:annotation>
        <xs:appinfo>
            <hj:generated-id name="ThreeId" attributeName="test:tid" transient="false"/>
        </xs:appinfo>
    </xs:annotation>
    <!-- ... -->
</xs:complexType>
```

<p>The <code>hj:generated-id</code> customization element has a number of settings like Java type and XML Schema type of the generated id property, its name (in Java) an attribute (in XML) and so on (see <a href="https://web.archive.org/web/20150929034200/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-id.html" class="external-link" rel="nofollow">Xsddoc on <code>hj:generated-id</code></a> for details).</p>

<p>One of the most important things worth mentioning here is the <code>transient</code> attribute. It is <code>false</code> by default which means that identifier property will appear as an attribute in XML. You may set it to <code>false</code> - in this case identifier property will be generated as <code>@XmlTransient</code> and will not appear in your XML.</p>

<p>Since 0.5.7 you can use the <code>hj:generated-id</code> customization on mapped superclasses. This will force generation of the identifier property on the mapped superclass.</p>

<h2 id="Customizingpropertiesandassociations-Customizingthegeneratedversionproperty">Customizing the generated version property</h2>

<p>By default Hyperjaxb3 does not generate artificial version properties. You can, however, generate a version property by customizing your type with <a href="https://web.archive.org/web/20150929034200/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-version.html" class="external-link" rel="nofollow"><code>hj:generated-version</code></a> element:</p>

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

<h2 id="Customizingpropertiesandassociations-Customizinggeneratedproperties">Customizing generated properties</h2>

<p>Apart from identifier and version, in certain cases Hyperjaxb3 may have to generate additional properties. For instance, consider a construct like:</p>

```xml
<xsd:any namespace="##other" processContents="strict" minOccurs="0" maxOccurs="1"/>
```

<p>Since this "any" property can't be persisted directly with JPA, Hyperjaxb3 will generate an additiona wrapping property. The <a href="https://web.archive.org/web/20150929034200/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/generated-property.html" class="external-link" rel="nofollow"><code>hj:generated-property</code></a> customization element allows you to customize this generated property. For instance, you can customize the name of the generated property:</p>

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

> As of 2.1.13, JAXB RI [seems to have a problem](https://github.com/eclipse-ee4j/jaxb-ri/issues/773) processing customizations for `xsd:any. You can only customize such properties via the parent class as shown above.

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
