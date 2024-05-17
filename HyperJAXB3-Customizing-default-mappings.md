<h1 id="Customizingdefaultmappings-Customizingdefaultmappings">Customizing default mappings</h1>

<h2 id="Customizingdefaultmappings-Customizingdefaultmappings-Introduction">Customizing default mappings - Introduction</h2>

<p>Although Hyperjaxb3 is highly customizable, you don't actually <em>have</em> to customize. If you don't customize, Hyperjaxb3 will follow its default strategies when generating mappings. For instance default strategy for collection mapping is one-to-many with join columns, default generated identifier property will be called <code>Hjid</code> and typed as <code>long</code> and so on.</p>

<p>No matter how reasonable and good default mappings are, there may be need to override the globally - for all entities, all properties. For instance, you may want map 1:M properties using a join table (instead of the default join column). While you you can surely use the <a href="/web/20150929033833/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingtheone-to-manyproperty"><code>hj:one-to-many</code> customization</a> for each of your 1:M properties, this will require a lot of work.</p>

<p>To address such "global customization tasks" Hyperjaxb3 provides the possibility to customize default mappings. This is accomplished by customizing the schema with the <a href="https://web.archive.org/web/20150929033833/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/element/persistence.html" class="external-link" rel="nofollow"><code>hj:persistence</code></a> element:</p>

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
> * [DefaultCustomizations.xml](https://github.com/highsource/jaxb-tools/blob/master/hyperjaxb/ejb/plugin/src/main/resources/org/jvnet/hyperjaxb3/ejb/strategy/customizing/impl/DefaultCustomizations.xml)
> 
> So when you define your `hj:persistence` customization, you actually override the default `hj:persistence`.

> You don't need to provide the complete configuration of the customization element. It is enough to define only what you need to override. Missing attrbutes and elements will be taken from default mappings.

<h3 id="Customizingdefaultmappings-Overridingandmergingcustomizations">Overriding and merging customizations</h3>

<h2 id="Customizingdefaultmappings-Customizingthedefaultentity">Customizing the default entity</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultmappedsuperclass">Customizing the default mapped superclass</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultembeddable">Customizing the default embeddable</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultidentifierproperty">Customizing the default identifier property</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultgeneratedidentifierproperty">Customizing the default generated identifier property</h2>

<p>See <a href="https://web.archive.org/web/20150929033833/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/generated-id.html" class="external-link" rel="nofollow"><code>hj:default-generated-id</code></a>.</p>

```xml
<hj:persistence>
    <hj:default-generated-id name="MyId" transient="true">
        <orm:column name="MY_ID"/>
    </hj:default-generated-id>
</hj:persistence>
```

<p>This will make all the generated identifier properties to be named <code>MyId</code> (instead of <code>Hjid</code>) by default. They'll be also generated transient.</p>

<h2 id="Customizingdefaultmappings-Customizingthedefaultembeddedidentifierproperty">Customizing the default embedded identifier property</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultversionproperty">Customizing the default version property</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultgeneratedversionproperty">Customizing the default generated version property</h2>

<p>See <a href="https://web.archive.org/web/20150929033833/http://static.highsource.org/hyperjaxb3/hyperjaxb3-ejb/hyperjaxb3-ejb-schemas/hyperjaxb3-ejb-schemas-customizations/xsddoc/http___hyperjaxb3.jvnet.org_ejb_schemas_customizations/complexType/generated-version.html" class="external-link" rel="nofollow"><code>hj:default-generated-version</code></a>.</p>

<p>Example:</p>

```xml
<hj:persistence>
    <hj:default-generated-version name="Version"/>
</hj:persistence>
```

<p>This will make all the generated version properties to be named <code>Version</code> (instead of <code>Hjversion</code>) by default.</p>

<p>Note that Hyperjaxb3 will not generate version properties by default. If you want to generate version property for a certain type, use the <a href="/web/20150929033833/http://confluence.highsource.org/display/HJ3/Customization+Guide#CustomizationGuide-Customizingthegeneratedversionproperty"><code>hj:generated-version</code></a> customization. If you want to generate version properties for all the types, set the <code>forced</code> attribute of the <code>hj:default-generated-version</code> element to <code>true</code>:</p>

```xml
<hj:persistence>
    <hj:default-generated-version forced="true"/>
</hj:persistence>
```

<h2 id="Customizingdefaultmappings-Customizingthedefaultbasicproperty">Customizing the default basic property</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultto-onemapping">Customizing the default to-one mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultto-manymapping">Customizing the default to-many mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultmany-to-onemapping">Customizing the default many-to-one mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultone-to-manymapping">Customizing the default one-to-many mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultone-to-onemapping">Customizing the default one-to-one mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultmany-to-manymapping">Customizing the default many-to-many mapping</h2>

<h2 id="Customizingdefaultmappings-Customizingthedefaultembeddedmapping">Customizing the default embedded mapping</h2>