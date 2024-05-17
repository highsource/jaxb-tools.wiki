<h1 id="Per-typecustomizations-Per-typecustomization">Per-type customization</h1>

<p>Previous sections explained how you can customize mapping generated for a certain property. A further feature of Hyperjaxb3 is the ability to customize all properties of the certain type (I mean an XML Schema type here) with one shot. This allows you to express things like "all strings must be mapped to columns of length 1000" or "properties of <code>xs:hexBinary</code> are mapped as LOBs".</p>

<p>Since single and collection properties of the same type have different mappings, per-type customizations are distinguished by cardinality. You will typically use <a href="https://web.archive.org/web/20150929032130/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/single-property.html" class="external-link" rel="nofollow"><code>hj:default-single-property</code></a> element for single properties and <a class="unresolved" href="#"><code>hj:default-collection-property</code></a> element for collection properties.</p>

<h2 id="Per-typecustomizations-Per-typecustomizationforsingleproperties">Per-type customization for single properties</h2>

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

<h2 id="Per-typecustomizations-Per-typecustomizationforcollectionproperties">Per-type customization for collection properties</h2>

<p><a class="unresolved" href="#">Not supported at the moment.</a></p>