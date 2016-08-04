# The Hibernate ORM Roadmap

An aggregation to individual wikis for each major release (5.2, 6.0, etc) - distinguish between released and planned versions...
- Planned versions
    * [6.0]
    * [7.0]
* Feature Versions (a group of changes that support one "feature" - generally would lead to a planned major release, often in conjunction with other active "Feature Versions" plans)
    * atm - none
* Released versions
    * [5.2](https://github.com/hibernate/hibernate-orm/wiki/Roadmap5.2) ([Release Notes](https://github.com/hibernate/hibernate-orm/wiki/v5.2))



## 5.2

* Java 8 required for runtime
* JPA support defined directly by hibernate-core - Session extends EntityManager, SessionFactory exyends EntityManagerFactory, etc.
* Gail's OperationalContext
* ProcedureCall support for calling functions (?)
* @Deprecated + @Incubating in preparation for 6.0

## 6.0

Integrate SQM + related work

* https://github.com/hibernate/hibernate-orm/wiki/6.0---Type-redesign
* https://github.com/hibernate/hibernate-orm/wiki/6.0-persister-redesign

## 7.0

The brunt of 7.0 work will revolve around 2 major features:

### "extended" JPA mapping/config xml schemas

... and deprecating the legacy Hibernate forms (`cfg.xml` and `hbm.xml`).  The extended schema incorporates Hibernate-specific features into the standard JPA XML format.  Each model is read via JAXB.  For a short time we will continue to accept the legacy, deprecated forms via "converters" that use the JAXB models to perform the transformations.  These converters can be used at run-time or at build-time (via Gradle plugin, etc).

Much of this work is already done in a branch.  

Note that the converter does have some limitations in terms of not supporting a few `hbm.xml` features.

### Jandex

Jandex is a library for reading Java type metadata without loading the Class into ClassLoader.  This includes access to members and annotations, both of which we want to leverage.  When running in WildFly, we would be handed this Jandex IndexView (improved bootstrap perf).  Otherwise, we'd need to build the IndexView ourselves (given the MetadataSources).  I'd also like to see an option to build this IndexView at build time and create an "easily de-serialized serial form of this IndexView (again, improved bootstrap perf).

Then the idea is to take this Jandex IndexView and "augment it" from XML mappings (see first discussion).  This "augmented" IndexView represents a completely normalized view of the application's domain model and mapping information, regardless of actual source.