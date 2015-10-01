Ultimately, as much as possible, I'd like the model (`org.hibernate.sqm.domain.ModelMetadata`) to be defined in terms of the JPA type model (`javax.persistence.metamodel.Type`).

This would allow easier interpretation of Criteras in SQM becase we could just grab the type info (which would be the Hibernate impls, with access to the Hibernate Types) from the Criteria nodes.

This might require some SQM-defined extensions to the JPA model however to account for dynamic models, bags, and other Hibernate specific features.  It would also require hibernate-core and hibernate-entitymanager to become merged (which we want to do anyway) so that hibernate-core can build and expose the JPA type model.