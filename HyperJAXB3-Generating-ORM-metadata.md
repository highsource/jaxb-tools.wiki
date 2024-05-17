<h2 id="Reference-singlepage-GeneratingORMmetadata">Generating ORM metadata</h2>

<h3 id="Reference-singlepage-Generatingannotationsormappingfiles">Generating annotations or mapping files</h3>

> Please note that Hyperjaxb3 normalizes and collapses whitespace when generating string fields of annotations. Please see [this issue](https://web.archive.org/web/20150929032052/http://jira.highsource.org/browse/HJIII-14) for more information.

<h3 id="Reference-singlepage-Mappingschema-derivedclasses">Mapping schema-derived classes</h3>

<h4 id="Reference-singlepage-Mappingschema-derivedclassesasentities">Mapping schema-derived classes as entities</h4>

<p>By default, Hyperjaxb3 will map schema-derived classes as entities.</p>

<p>Schema fragment:</p>

```xml
<xsd:complexType name="PurchaseOrderType">
  <xsd:sequence>
    <xsd:element name="shipTo" type="USAddress"/>
    <xsd:element name="billTo" type="USAddress"/>
    <xsd:element ref="comment" minOccurs="0"/>
    <xsd:element name="items" type="Items"/>
  </xsd:sequence>
  <xsd:attribute name="orderDate" type="xsd:date"/>
</xsd:complexType>
```

<p>Produces:</p>

```java
@Entity(name = "PurchaseOrderType")
@Table(name = "PURCHASEORDERTYPE")
@Inheritance(strategy = InheritanceType.JOINED)
public class PurchaseOrderType
    implements Equals, HashCode
{ ... }
```

<p>Entity name is typically the local name of the class and table name is derived from the class name. You can customize both (and much more) using the customization element <code>hj:entity</code>:</p>

```xml
<jaxb:bindings node="xs:complexType[@name='PurchaseOrderType']">
    <hj:entity name="PO">
        <orm:table name="PO"/>
    </hj:entity>
</jaxb:bindings>
```

<p>Produces:</p>

```java
@Entity(name = "PO")
@Table(name = "PO")
@Inheritance(strategy = InheritanceType.JOINED)
public class PurchaseOrderType
    implements Equals, HashCode
{ ... }
```

> For better compatibility, entity names should not contain dots. Prior to version 0.5.5 HJ3 used fully qualified class names as entity names. It worked fine with Hibernate but caused problems in other persistence providers.

<h4 id="Reference-singlepage-Mappingschema-derivedclassesasmappedsuperclasses">Mapping schema-derived classes as mapped superclasses</h4>

<p>TODO</p>

<h4 id="Reference-singlepage-Mappingschema-derivedclassesasembeddable">Mapping schema-derived classes as embeddable</h4>

<p>JPA provides support for <em>embeddable</em> classes which represent entity state but do not have persistent identity of their own. You may instruct Hyperjaxb3 to map your schema-derived class as embeddable class by using the <code>hj:embeddable</code> customization element:</p>

```xml
<xs:complexType name="PrimaryPhoneType">
    <xs:annotation>
        <xs:appinfo>
            <hj:embeddable/>
        </xs:appinfo>
    </xs:annotation>
    <xs:sequence>
        <xs:element name="phoneNumber" type="xs:string" nillable="false"/>
        <xs:element name="phoneType" type="xs:string" nillable="false"/>
    </xs:sequence>
</xs:complexType>
```

<p>JPA poses strict limitations on embeddable classes. In particular, only simple properties are allowed in embeddable classes. If your embeddable class has properties which are not supported in JPA, they will be made transient automatically.</p>

<p>In order to avoid name collisions, Hyperjaxb3 by default generates the <code>attribute-override</code> definitions and provides syntetic column names:</p>

```java
@Embedded
@AttributeOverrides({
    @AttributeOverride(name = "phoneNumber", column = @Column(name = "PRIMARYPHONEITEM_PHONENUMBER")),
    @AttributeOverride(name = "phoneType", column = @Column(name = "PRIMARYPHONEITEM_PHONETYPE"))
})
public PrimaryPhoneType getPrimaryPhoneItem() { ... }
```

<p>Single property which references an embeddable class will can be mapped as <code>embedded</code> (default) or <code>embedded-id</code>.</p>

<h4 id="Reference-singlepage-Ignoringschema-derivedclasses">Ignoring schema-derived classes</h4>

<p>If you don't want to map a certain class, you can annotate it with <code>&lt;hj:ignored/&gt;</code>:</p>

```xml
<xs:complexType name="MyType">
    <xs:annotation>
        <xs:appinfo>
            <hj:ignored/>
        </xs:appinfo>
    </xs:annotation>
    <!-- ... -->
</xs:complexType>
```

<h4 id="Reference-singlepage-Ignoringpackages">Ignoring packages</h4>

<p><em>Since 0.5.5.</em></p>

<p>In certain cases you may want to exclude whole packages from mapping. Here's how to do it:</p>

**schema-ignored.xsd**

```xml
<xsd:schema ...
    xmlns:jaxb="http://java.sun.com/xml/ns/jaxb"
    xmlns:hj="http://hyperjaxb3.jvnet.org/ejb/schemas/customizations"
 
    jaxb:extensionBindingPrefixes="hj">
 
    <xsd:annotation>
        <xsd:appinfo>
            <jaxb:schemaBindings>
                <jaxb:package name="org.jvnet.hyperjaxb3.ejb.tests.issuesignored"/>
            </jaxb:schemaBindings>
            <hj:ignored-package name="org.jvnet.hyperjaxb3.ejb.tests.issuesignored"/>
        </xsd:appinfo>
    </xsd:annotation>
 
    <!-- ... -->
 
</xsd:schema>
```

<p>You can do the same in bindings file:</p>

```xml
<!-- ... -->
<jaxb:bindings schemaLocation="schema-ignored.xsd" node="/xsd:schema">
    <jaxb:schemaBindings>
        <jaxb:package name="org.jvnet.hyperjaxb3.ejb.tests.issuesignored"/>
    </jaxb:schemaBindings>
    <hj:ignored-package name="org.jvnet.hyperjaxb3.ejb.tests.issuesignored"/>
</jaxb:bindings>
<!-- ... -->
```

<p>Due to certain techical limitations you need to specify the package name in <code>hj:ignored-package/@name</code>.</p>

<h3 id="Reference-singlepage-Mappingproperties">Mapping properties</h3>

<h4 id="Reference-singlepage-Taxonomyofproperties">Taxonomy of properties</h4>

<h5 id="Reference-singlepage-Cardinality">Cardinality</h5>

<h5 id="Reference-singlepage-Type">Type</h5>

<h5 id="Reference-singlepage-Homogenity,heterogenity">Homogenity, heterogenity</h5>

<h5 id="Reference-singlepage-Elementreferenceproperties">Element reference properties</h5>

<h4 id="Reference-singlepage-Ignoringproperties">Ignoring properties</h4>

<h4 id="Reference-singlepage-Identifierproperty">Identifier property</h4>

<p>JPA requires entities to have primary keys. To satisfy this requirement, you can select an identifier property using a <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Selectingtheidentifierproperty">customization</a> or let Hyperjaxb3 generate an identifier property for you. Below is the identifier property which will be generated by default:</p>

```java
@XmlAttribute(name = "Hjid")
protected Long hjid;
 
@Id
@Column(name = "HJID")
@GeneratedValue(strategy = GenerationType.AUTO)
public Long getHjid() {
    return hjid;
}
 
public void setHjid(Long value) {
    this.hjid = value;
}
```

<p>You still can customize the identifier property <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthegeneratedidentifierproperty">generated for a certain entity</a> or even <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthedefaultgeneratedidentifierproperty">by default for all entities</a>.</p>

<h4 id="Reference-singlepage-Versionproperty">Version property</h4>

<p>Version properties are optional in JPA, but they are very useful for handling optimistic locking. You can select one of your properties as the version property using the <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Selectingtheversionproperty">customization</a>. If you don't have a suitable property, you may also customize Hyperjaxb3 to generate a version property for you:</p>

```xml
<xsd:complexType name="MyType">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:generated-version/>
        </xsd:appinfo>
    </xsd:annotation>
    <xsd:sequence>
        <xsd:element name="value" type="xsd:string" minOccurs="0"/>
    </xsd:sequence>
</xsd:complexType> 
```

<p>Here's what will be generated:</p>

```java
@Version
@Column(name = "HJVERSION")
public Long getHjversion() {
    return hjversion;
}
 
public void setHjversion(Long value) {
    this.hjversion = value;
}
```

<p>You can customize the version property <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthegeneratedversionproperty">generated for a certain entity</a> or <a href="/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthedefaultgeneratedversionproperty">by default for all entities</a>.</p>

<h4 id="Reference-singlepage-Singleproperty">Single property</h4>

<h5 id="Reference-singlepage-Basicsingleproperty">Basic single property</h5>

<p>Simple-typed single properties are mapped as <code>@Basic</code> properties:</p>

```xml
<xs:complexType name="simpleTypesType">
    <xs:sequence>
        <xs:element name="string" type="xs:string" minOccurs="0"/>
    </xs:sequence>
</xs:complexType>
```

```java
protected String string;
 
@Basic
@Column(name = "STRING", length = 255)
public String getString() {
    return string;
}
public void setString(String value) {
    this.string = value;
}
```

<p>If Java type of the simple property is not supported by JPA, such properties will be wrapped:</p>

```xml
<xs:element name="duration" type="xs:duration" minOccurs="0"/>
```

```java
protected Duration duration;
@Transient
public Duration getDuration() {
    return duration;
}
 
public void setDuration(Duration value) {
    this.duration = value;
}
 
@Basic
@Column(name = "DURATIONITEM", length = 127)
public String getDurationItem() {
    return XmlAdapterUtils.unmarshall(DurationAsString.class, this.getDuration());
}
 
public void setDurationItem(String target) {
    setDuration(XmlAdapterUtils.marshall(DurationAsString.class, target));
}
```

<h6 id="Reference-singlepage-ConsideringXMLSchemafacets">Considering XML Schema facets</h6>

<p>Hyperjaxb3 considers XML Schema facets when generating length, scale and precision:</p>

```xml
<xsd:simpleType name="digits">
    <xsd:restriction base="xsd:decimal">
        <xsd:totalDigits value="5"/>
        <xsd:fractionDigits value="2"/>
    </xsd:restriction>
</xsd:simpleType>
 
<xsd:complexType ...>
    <xsd:sequence>
        <xsd:element name="digits" minOccurs="0" type="test:digits"/>
    </xsd:sequence>
</xsd:complexType>
```

```java
protected BigDecimal digits;
@Basic
@Column(name = "DIGITS", precision = 5, scale = 2)
public BigDecimal getDigits() {
    return digits;
}
 
public void setDigits(BigDecimal value) {
    this.digits = value;
}
```

<p>Hyperjaxb3 considers the following facets:</p>
<ul>
	<li><code>xsd:minLength</code></li>
	<li><code>xsd:maxLength</code></li>
	<li><code>xsd:length</code></li>
	<li><code>xsd:totalDigits</code></li>
	<li><code>xsd:fractionDigits</code></li>
</ul>


<h6 id="Reference-singlepage-Temporalproperty">Temporal property</h6>

<p>Temporal properties (typed <code>xsd:dateTime</code>, <code>xsd:date</code>, <code>xsd:time</code> and so on) will be mapped as temporal JPA properties. Hyperjaxb3 will choose temporal type as <code>TIMESTAMP</code>, <code>DATE</code> or <code>TIME</code> depending on the XML Schema type of the temporal property.</p>

<p>Temporal properties are typically mapped onto <code>XMLGregorianCalendar</code> which is not supported by JPA - and therefor must be wrapped:</p>

```xml
<xs:element name="dateTime" type="xs:dateTime" minOccurs="0"/>
```

```java
@XmlSchemaType(name = "dateTime")
protected XMLGregorianCalendar dateTime;
@Transient
public XMLGregorianCalendar getDateTime() {
    return dateTime;
}
public void setDateTime(XMLGregorianCalendar value) {
    this.dateTime = value;
}
@Basic
@Column(name = "DATETIMEITEM")
@Temporal(TemporalType.TIMESTAMP)
public Date getDateTimeItem() {
    return XmlAdapterUtils.unmarshall(XMLGregorianCalendarAsDateTime.class, this.getDateTime());
}
 
public void setDateTimeItem(Date target) {
    setDateTime(XmlAdapterUtils.marshall(XMLGregorianCalendarAsDateTime.class, target));
}
```

<h6 id="Reference-singlepage-Enumeratedproperty">Enumerated property</h6>

<p>Enumerated properties are typically mapped as enumerated JPA properties:</p>

```xml
    <xsd:simpleType name="SexType">
        <xsd:restriction base="xsd:string">
            <xsd:enumeration value="Male"/>
            <xsd:enumeration value="Female"/>
        </xsd:restriction>
    </xsd:simpleType>
 
...
    <xsd:element name="sex" type="test:SexType"/>
...
```

```java
@XmlElement
protected SexType sex;
 
@Basic
@Column(name = "SEX")
@Enumerated(EnumType.STRING)
public SexType getSex() {
    return sex;
}
 
public void setSex(SexType value) {
    this.sex = value;
}
```

<p>You can also map the enumerated property as value (instead of enumeration):</p>

```xml
<xsd:element name="sex" type="test:SexType">
    <xsd:annotation>
        <xsd:appinfo>
            <hj:basic>
                <hj:enumerated-value/>
            </hj:basic>
        </xsd:appinfo>
    </xsd:annotation>
</xsd:element>
```

```java
@XmlElement(required = true)
protected SexType sex;
 
@Transient
public SexType getSex() {
    return sex;
}
 
public void setSex(SexType value) {
    this.sex = value;
}
 
@Basic
@Column(name = "SEXITEM")
public String getSexItem() {
    return ((this.getSex() == null)?null:this.getSex().value());
}
 
public void setSexItem(String target) {
    setSex(((target == null)?null:SexType.fromValue(target)));
}
```

<h6 id="Reference-singlepage-LOBproperty">LOB property</h6>

<p>Binary properties (<code>xsd:hexBinary</code>, <code>xsd:base64Binary</code>) will be mapped as LOB properties:</p>

```xml
<xs:element name="base64Binary" type="xs:base64Binary" minOccurs="0"/>
```

```java
protected byte[] base64Binary;
 
@Basic
@Column(name = "BASE64BINARY")
@Lob
public byte[] getBase64Binary() {
    return base64Binary;
}
public void setBase64Binary(byte[] value) {
    this.base64Binary = ((byte[]) value);
}
```

<h6 id="Reference-singlepage-DOMproperty">DOM property</h6>

<p>Generic properties represented in the Java model by DOM elements will be wrapped and mapped as String (XML representation of the DOM element):</p>

```xml
<xsd:complexType ...>
    <xsd:sequence>
        <xsd:any namespace="##any" processContents="skip" minOccurs="0" maxOccurs="1"/>
    </xsd:sequence>
</xsd:complexType>
```

```java
@XmlAnyElement
protected Element any;
 
@Transient
public Element getAny() {
    return any;
}
 
public void setAny(Element value) {
    this.any = value;
}
 
@Basic
@Column(name = "ANYITEM")
@Lob
public String getAnyItem() {
    return XmlAdapterUtils.unmarshall(ElementAsString.class, this.getAny());
}
 
public void setAnyItem(String target) {
    setAny(XmlAdapterUtils.marshall(ElementAsString.class, target));
}
```

<h6 id="Reference-singlepage-Generic(&quot;any&quot;-type)property">Generic ("any"-type) property</h6>

<p>A further JAXB feature is generic or any-type properties like those generated from <code>xsd:anyType</code>-typed elements or <code>xsd:any</code> with strict processing:</p>

```xml
<xsd:any namespace="##other" processContents="strict" minOccurs="0" maxOccurs="1"/>
```

<p>Turns into:</p>

```java
@XmlAnyElement(lax = true)
protected Object any;
 
public Object getAny() {
    return any;
}
 
public void setAny(Object value) {
    this.any = value;
}
```

<p>JPA can't handle these generic properties. Hyperjaxb3's approach to handle this scenario is to adapt the property by marshalling its contents into string in getter and unmarshalling the string in setter. By default, Hyperjaxb3 uses the context path of the currently processed schema (or schemas).</p>

```java
public final static String AnyObjectContextPath = "org.jvnet.hyperjaxb3.ejb.tests.any";
 
@Basic
@Column(name = "AnyObject")
public String getAnyObject() {
    if (JAXBContextUtils.isMarshallable(AnyObjectContextPath , this.getAny())) {
        return JAXBContextUtils.marshal(AnyObjectContextPath , this.getAny());
    } else {
        return null;
    }
}
 
public void setAnyObject(String target) {
    if (target!= null) {
        setAny(JAXBContextUtils.unmarshal(AnyObjectContextPath , target));
    }
}
```

<p>The approach presented above is quite similar to the way how the DOM elements are processed. The only difference is that instead of using XML parsing and serialization, contents of the property are marshalled/unmarshalled with JAXB context.</p>

> You can use the hj:generated-property customization element to [customize the generated property](https://web.archive.org/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizinggeneratedproperties) or hj:jaxb-context to [customize the path of the JAXB context](https://web.archive.org/web/20150929032052/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-CustomizingJAXBcontextpath) used for marshalling/unmarshalling.

<h5 id="Reference-singlepage-Complexsingleproperty">Complex single property</h5>

<h6 id="Reference-singlepage-Mappingasmany-to-one">Mapping as <code>many-to-one</code></h6>

<p>By default complex single properties are mapped as <code>@ManyToOne</code>:</p>

```xml
<xs:element name="single" type="complexType" minOccurs="0"/>
```

```java
protected ComplexType single;
 
@ManyToOne(targetEntity = ComplexType.class, cascade = {
    CascadeType.ALL
})
@JoinColumn(name = "SINGLE_COMPLEXTYPESTYPE_HJID")
public ComplexType getSingle() {
    return single;
}
 
public void setSingle(ComplexType value) {
    this.single = value;
}
```

<h6 id="Reference-singlepage-Mappingasone-to-one">Mapping as <code>one-to-one</code></h6>

<p>You can use the <code>hj:one-to-one</code> customization element to map your complex single property as <code>@OneToOne</code> instead of <code>@ManyToOne</code>:</p>

```xml
<xs:element name="one-to-one-join-column" type="test:three" minOccurs="0">
    <xs:annotation>
        <xs:appinfo>
            <hj:one-to-one>
                <orm:join-column name="O2OJC_THREE_ID"/>
            </hj:one-to-one>
        </xs:appinfo>
    </xs:annotation>
</xs:element>
```

```java
@XmlElement(name = "one-to-one-join-column")
protected Three oneToOneJoinColumn;
 
@OneToOne(targetEntity = Three.class, cascade = {
    CascadeType.ALL
})
@JoinColumn(name = "O2OJC_THREE_ID")
public Three getOneToOneJoinColumn() {
    return oneToOneJoinColumn;
}
 
public void setOneToOneJoinColumn(Three value) {
    this.oneToOneJoinColumn = value;
}
```

<h6 id="Reference-singlepage-Mappingasembedded">Mapping as <code>embedded</code></h6>

<p>If the target class is made <em>embeddable</em>, the complex single property can be mapped either as <code>embedded</code> or as <code>embedded-id</code> property.</p>

<p>Consider the following example:</p>

```xml
<xs:complexType name="PrimaryPhoneType">
    <xs:annotation>
        <xs:appinfo>
            <hj:embeddable/>
        </xs:appinfo>
    </xs:annotation>
    <xs:sequence>
        <xs:element name="phoneNumber" type="xs:string" nillable="false"/>
        <xs:element name="phoneType" type="xs:string" nillable="false"/>
    </xs:sequence>
</xs:complexType>
```

<p>By default, complex single properties referencing the <code>PrimaryPhoneType</code> will be automatically turned mapped as <code>embedded</code>. You can further customize this mapping using <code>hj:embedded</code> customization element. For instance, you can specify <code>orm::attribute-override</code> elements to override column mappings:</p>

```xml
<xs:complexType name="EmployeeType">
    <xs:sequence>
        <!-- ... -->
        <xs:element name="primaryPhone" nillable="true" minOccurs="0" type="PrimaryPhoneType">
            <xs:annotation>
                <xs:appinfo>
                    <hj:embedded>
                        <orm:attribute-override name="phoneNumber">
                            <orm:column name="phone_no"/>
                        </orm:attribute-override>
                        <orm:attribute-override name="phoneType">
                            <orm:column name="phone_type_id"/>
                        </orm:attribute-override>
                    </hj:embedded>
                </xs:appinfo>
            </xs:annotation>
        </xs:element>
    </xs:sequence>
</xs:complexType>
```

<h6 id="Reference-singlepage-Mappingasembedded-id">Mapping as <code>embedded-id</code></h6>

<p>Alternatively, you can map a complex single property which references an embeddable class as <code>embedded-id</code>. This is not a default mapping, you have to use the <code>hj:embedded-id</code> customization element to enable this:</p>

```xml
<xs:complexType name="embeddableIdType">
    <xs:annotation>
        <xs:appinfo>
            <hj:embeddable/>
        </xs:appinfo>
    </xs:annotation>
    <xs:sequence>
        <xs:element name="id1" type="xs:long" minOccurs="0"/>
        <xs:element name="id2" type="xs:long" minOccurs="0"/>
    </xs:sequence>
</xs:complexType>
<xs:complexType name="entityWithEmbeddedIdType">
    <xs:sequence>
        <xs:element name="id" type="embeddableIdType">
            <xs:annotation>
                <xs:appinfo>
                    <hj:embedded-id/>
                </xs:appinfo>
            </xs:annotation>
        </xs:element>
    </xs:sequence>
</xs:complexType>
```

<p>This will instruct HJ3 to generate an <code>embedded-id</code> property:</p>

```java
@EmbeddedId
@AttributeOverrides({
    @AttributeOverride(name = "id1", column = @Column(name = "ID_ID1")),
    @AttributeOverride(name = "id2", column = @Column(name = "ID_ID2"))
})
public EmbeddableIdType getId() { ... }
```

<p>Accordingly, no further identifier properties will be generated in this case.</p>

> Many thanks to **Joachim Björklund** for implementing the embedded-id support.

<h5 id="Reference-singlepage-Heterogeneoussingleproperty">Heterogeneous single property</h5>

<p>TODO</p>

<h5 id="Reference-singlepage-Elementreferenceproperty">Element reference property</h5>

<p>TODO</p>

<h5 id="Reference-singlepage-Defaultmappingsforsingleproperties">Default mappings for single properties</h5>

<h6 id="Reference-singlepage-Defaultmappingsforsimplesingleproperties">Default mappings for simple single properties</h6>

Default mappings for simple properties are defined on the per-type basis in [default customizations](https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/plugin/src/main/resources/org/jvnet/hyperjaxb3/ejb/strategy/customizing/impl/DefaultCustomizations.xml). These mappings are developed based on the XML Schema type hierarchy :

![image](https://github.com/highsource/jaxb-tools/assets/61973605/d4273d82-efa5-4d18-80ef-b0ad123eadb1)

<p>Below is the table describing default mappings for XML Schema build-in types:</p>

<div class="table-wrap"><table class="confluenceTable tablesorter"><thead><tr class="sortableHeader">
<th class="confluenceTh sortableHeader" data-column="0"><div class="tablesorter-header-inner"><p>#</p></div></th>
<th class="confluenceTh sortableHeader" data-column="1"><div class="tablesorter-header-inner"><p>Type</p></div></th>
<th class="confluenceTh sortableHeader" data-column="2"><div class="tablesorter-header-inner"><p>Mapping</p></div></th>
</tr></thead><tbody>

<tr>
<td class="confluenceTd"><p>3.2.1</p></td>
<td class="confluenceTd"><p>xsd:string</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column length="255"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.3</p></td>
<td class="confluenceTd"><p>xsd:decimal</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="10" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.4</p></td>
<td class="confluenceTd"><p>xsd:float</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="10" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.5</p></td>
<td class="confluenceTd"><p>xsd:double</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="10" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.6</p></td>
<td class="confluenceTd"><p>xsd:duration</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column length="127"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.7</p></td>
<td class="confluenceTd"><p>xsd:dateTime</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>TIMESTAMP</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.8</p></td>
<td class="confluenceTd"><p>xsd:time</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>TIME</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.9</p></td>
<td class="confluenceTd"><p>xsd:date</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.10</p></td>
<td class="confluenceTd"><p>xsd:gYearMonth</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.11</p></td>
<td class="confluenceTd"><p>xsd:gYear</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.12</p></td>
<td class="confluenceTd"><p>xsd:gMonthDay</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.13</p></td>
<td class="confluenceTd"><p>xsd:gDay</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.14</p></td>
<td class="confluenceTd"><p>xsd:gMonth</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:temporal>DATE</orm:temporal></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.15</p></td>
<td class="confluenceTd"><p>xsd:hexBinary</p></td>
<td class="confluenceTd">

```xml
<hj:basic><<orm:lob/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.2.16</p></td>
<td class="confluenceTd"><p>xsd:base64Binary</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:lob/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.3</p></td>
<td class="confluenceTd"><p>xsd:language</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column length="17"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.13</p></td>
<td class="confluenceTd"><p>xsd:integer</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.16</p></td>
<td class="confluenceTd"><p>xsd:long</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.17</p></td>
<td class="confluenceTd"><p>xsd:int</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="10"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.18</p></td>
<td class="confluenceTd"><p>xsd:short</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="5"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.19</p></td>
<td class="confluenceTd"><p>xsd:byte</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="3"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.21</p></td>
<td class="confluenceTd"><p>xsd:unsignedLong</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="20"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.22</p></td>
<td class="confluenceTd"><p>xsd:unsignedInt</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="10"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.23</p></td>
<td class="confluenceTd"><p>xsd:unsignedShort</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="5"/></hj:basic>
```

</td>
</tr>
<tr>
<td class="confluenceTd"><p>3.3.24</p></td>
<td class="confluenceTd"><p>xsd:unsignedByte</p></td>
<td class="confluenceTd">

```xml
<hj:basic><orm:column scale="0" precision="3"/></hj:basic>
```

</td>
</tr>
</tbody></table></div>


<h4 id="Reference-singlepage-Collectionproperty">Collection property</h4>

<h5 id="Reference-singlepage-Complexcollectionproperty">Complex collection property</h5>

<h5 id="Reference-singlepage-Complexbasicproperty">Complex basic property</h5>

<h5 id="Reference-singlepage-Heterogeneouscollectionproperty">Heterogeneous collection property</h5>