[Hibernate](https://hibernate.org/) is probably the most popular ORM package for Java.

In the context of [[JPA|HyperJAXB3 JPA]], Hibernate provides the [Hibernate EntityManager package](https://hibernate.org/orm/).

Hyperjaxb3 supports Hibernate. As the matter of fact, most of [[test projects|HyperJAXB3 Test Projects]] are tested with Hibernate.

<h1 id="Hibernate-Mavenartifact">Maven artifact</h1>

```xml
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-entitymanager</artifactId>
    <version>3.4.0.GA</version>
</dependency>
```

<h1 id="Hibernate-Persistenceproperties">Persistence properties</h1>

**persistence.properties**

```
hibernate.dialect=org.hibernate.dialect.HSQLDialect
hibernate.connection.driver_class=org.hsqldb.jdbcDriver
hibernate.connection.username=sa
hibernate.connection.password=
hibernate.connection.url=jdbc:hsqldb:target/test-database/database
hibernate.hbm2ddl.auto=create-drop
hibernate.cache.provider_class=org.hibernate.cache.HashtableCacheProvider
hibernate.jdbc.batch_size=0
```