<p>Both JAXB and JPA work with Java objects. JAXB provides objects with XML binding, JPA - with relational persistence. Unfortunatelly, combining these two technologies is complicated by the fact that there is a number of severe incompatibilities between them. These incompatibilities are mainly due to the limitations of JPA specifications. However, there are also few JAXB-specific issues.</p>

<p>In this section I'll explain major JAXB/JPA incompatibilities and sketch out solutions implemented in Hyperjaxb3.</p>

<h1 id="JAXBvs.JPA-JAXB/JPAconflicts">JAXB/JPA conflicts</h1>

<h2 id="JAXBvs.JPA-Limitedsupportforpropertytypes">Limited support for property types</h2>

<p>JPA only supports the following property types:</p>
<ul>
	<li>primitive types, wrappers of the primitive types;</li>
	<li><code>java.lang.String</code>;</li>
	<li><code>java.math.BigInteger</code>, <code>java.math.BigDecimal</code>;</li>
	<li><code>java.util.Date</code>, <code>java.util.Calendar</code>, <code>java.sql.Date</code>, <code>java.sql.Time</code>, <code>java.sql.Timestamp</code></li>
	<li>serializable types;</li>
	<li><code>byte[]</code>, <code>Byte[]</code>, <code>char[]</code>, <code>Character[]</code>;</li>
	<li>enums;</li>
	<li>entity types;</li>
	<li>collections of entity types;</li>
	<li>embeddable classes.</li>
</ul>


<p>As you see, this set is quite limited. Only a very small number of simple types is supported. Take, for instance a good old <code>java.net.URL</code> - it will be mapped as a serializiable type (so say goodbye to the nice string representation of the URL). JPA also does not provide any way to define own custom types (like "user-defined types" in Hibernate).</p>

<p>JAXB in its turn <em>does</em> use some simple types which are not supported by JPA, for instance:</p>

<ul>
	<li><code>javax.xml.namespace.QName</code> (<code>xsd:QName</code>),</li>
	<li><code>javax.xml.datatype.Duration</code> (<code>xsd:duration</code>),</li>
	<li><code>javax.xml.datatype.XMLGregorianCalendar</code> (<code>xsd:date</code>, <code>xsd:time</code>, <code>xsd:dateTime</code>, <code>xsd:gYearMonth</code>, <code>xsd:gYear</code>, <code>xsd:gMonthDay</code>, <code>xsd:gDay</code>, <code>xsd:gMonth</code>).</li>
</ul>


<p>Sometimes it is also desired to map a list of strings as a comma-separated strings, not as a collection</p>

<p>In order to allow these "custom" simple types to be mapped by JPA, Hyperjaxb3 adds another getter/setter pair which adapt the problematic property and perform conversion when accessed.</p>

<h2 id="JAXBvs.JPA-Collectionsofsimpletypes">Collections of simple types</h2>

<p>As the JPA spec excerpt above says, JPA supports collections of entity types <em>only</em>. So if you have a list of number or a set of strings, you can't map it with JPA. Not too POJO-friendly, I would say.</p>

<p>At the same time, JAXB generates collections of simple types quite naturally. For instance the following element:</p>

```xml
<xs:element name="myLongCollection" type="xs:long" minOccurs="0" maxOccurs="unbounded"/>
```

<p>This will quite naturally produce the following property:</p>

```java
public List<Long> getLong() {
    if (_long == null) {
        _long = new ArrayList<Long>();
    }
    return this._long;
}
```

<p>This property is not mappable with pure JPA. To overcome this, Hyperjaxb3 creates a new artificial entity and wrapes the simple collection as a collection of entities.</p>

<h2 id="JAXBvs.JPA-Heterogeneouscollections">Heterogeneous collections</h2>

<p>Depending on typing, collections may be homogeneous (all elements have the same common base type) or heterogeneous (elements have different types). Heterogeneous collections are not quite common in the POJO world, depelopers usually prefer homogeneous collections.</p>

<p>There are certain cases, when JAXB generates heterogeneous collection properties. For instance, if you have a repetable sequence in your schema, it's likely that you'll get a heterogeneous collection. Consider the following example:</p>

```xml
<xs:complexType name="heteroSequenceType">
    <xs:sequence>
        <!-- ... -->
        <xs:sequence maxOccurs="unbounded">
            <xs:element name="e" type="xs:string"/>
            <xs:element name="f" type="complexType"/>
        </xs:sequence>
        <!-- ... -->
    </xs:sequence>
</xs:complexType>
```

```java
/**
 * Gets the value of the eAndF property.
 * ...
 * Objects of the following type(s) are allowed in the list
 * {@link String }
 * {@link ComplexType }
 */
@Transient
public List<Object> getEAndF() {
    if (eAndF == null) {
        eAndF = new ArrayList<Object>();
    }
    return this.eAndF;
}
```

<p>The <code>EAndF</code> property is a heterogeneous list - it can contain strings as well as instances of <code>ComplexType</code> as well.</p>

<p>JPA can't map this type of collections. Therefore Hyperjaxb3 needs to "homogenize" the collection by introducing a new artificial entity capable of holding all the possible collection types - and adapting the heterogeneous collection property with a new homogenized collection.</p>

<p>This is probably the most complicated hack carried out by Hyperjaxb3.</p>

<h2 id="JAXBvs.JPA-JAXBElementproperties">JAXBElement properties</h2>

<p>In certain cases JAXB generates properties where the real value is wrapped into <code>javax.xml.bind.JAXBElement</code>. For instance, if you declare a <em>nillable</em> element, JAXB will wrap the actual value:</p>

```xml
<xs:element name="dateNillable" type="xs:date" minOccurs="0" nillable="true"/>
```

```java
public JAXBElement<XMLGregorianCalendar> getDateNillable() {
        return dateNillable;
}
```

<p>Needless to say, this type of properties can't be mapped by JPA. They have to be wrapped into collections of simplifies types.</p>

<h2 id="JAXBvs.JPA-DOMproperties">DOM properties</h2>

<p>A very useful extension of JAXB is <code>xjc:dom</code> which instructs JAXB to load a part of the XML document into an object structure as a DOM element - without any unmarshalling:</p>

```xml
<xs:element name="single" minOccurs="0">
    <xs:annotation>
        <xs:appinfo>
            <xjc:dom/>
        </xs:appinfo>
    </xs:annotation>
</xs:element>
```

```java
@XmlAnyElement
protected Element single;
 
public Element getSingle() {
    return single;
}
```

<p>DOM elements can't be persisted by JPA. Hyperjaxb3 solves this problem by converting the DOM into XML string in the wrapping property.</p>

<h2 id="JAXBvs.JPA-Generic(anytype)properties">Generic (<code>any</code> type) properties</h2>

<p>JAXB is capable of handling XML Schema's <code>xsd:any</code> constructs. Depending on the processing type (<code>strict</code>, <code>lax</code>, <code>skip</code>) you may get DOM properties (<code>skip</code> procesing), generic properties (<code>strict</code>) or even mixed properties. Generic properties may contain any object type available in current JAXB context. This contradicts JPA where you have to know the type of the associated entity.</p>

<p>To handle this case, Hyperjaxb3 marshalls the generic content and saves it as string.</p>