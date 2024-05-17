<h1 id="Miscellaneouscustomizations-Miscellaneouscustomizations">Miscellaneous customizations</h1>

<h2 id="Miscellaneouscustomizations-CustomizingJAXBcontextpath">Customizing JAXB context path</h2>

<p><a href="/web/20150929034230/http://confluence.highsource.org/display/HJ3/Reference+-+single+page#Reference-singlepage-Generic(&quot;any&quot;-type)property">"Any"-type properties</a> need a JAXB context for marshalling/unmarshalling operations. By default the context path of this JAXB context is derived from the compiled schemas. In some cases it may not be suitable and you may want to customize the context path. In order to do it, you may use the <a href="https://web.archive.org/web/20150929034230/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/jaxb-context.html" class="external-link" rel="nofollow"><code>hj:jaxb-context</code></a> customization element:</p>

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
>     <hj:field final="false"/>
> </hj:jaxb-context>
> ```
