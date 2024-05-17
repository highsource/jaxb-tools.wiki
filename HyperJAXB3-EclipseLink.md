[EclipseLink](https://eclipse.dev/eclipselink/) is an open source [[JPA Providers|HyperJAXB3 JPA Providers]] based on [[Oracle TopLink|HyperJAXB3 Oracle TopLink]] contribution from 2007. See also [Wikipedia entry on EclipseLink](https://en.wikipedia.org/wiki/EclipseLink).

<p>Sun Microsystems has selected the EclipseLink project to be the reference implementation for <a class="unresolved" href="#">JPA 2.0</a>.</p>

Hyperjaxb3 supports EclipseLink. EclipseLink is used for testing in a number of [[test projects|HyperJAXB3 Test Projects]].

<h1 id="EclipseLink-Mavenartifact">Maven artifact</h1>

```xml
<dependency>
    <groupId>org.eclipse.persistence</groupId>
    <artifactId>eclipselink</artifactId>
    <version>1.1.0</version>
</dependency>
```

<h1 id="EclipseLink-Persistenceproperties">Persistence properties</h1>

**persistence.properties**

```
eclipselink.jdbc.driver=org.hsqldb.jdbcDriver
eclipselink.jdbc.url=jdbc:hsqldb:target/test-database/database
eclipselink.jdbc.user=sa
eclipselink.jdbc.password=
eclipselink.ddl-generation=create-tables
eclipselink.target-database=org.eclipse.persistence.platform.database.HSQLPlatform
eclipselink.create-ddl-jdbc-file-name=target/test-database/create.ddl
eclipselink.drop-ddl-jdbc-file-name=target/test-database/drop.ddl
eclipselink.logging.level=ALL
```           
        
    
        