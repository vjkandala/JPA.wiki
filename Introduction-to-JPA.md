
JPA - 
Java Persistence API which provides the specification for accessing the database.It handles storing the object, retrieve and handles entire transaction management.

javax.persistence.EntityManager is starting point to work with JPA.

**An EntityManager instance is associated with a persistence context**. A persistence context is a set of entity instances in which for any persistent entity identity there is a unique entity instance. Within the persistence context, the entity instances and their lifecycle are managed. The EntityManager API is used to create and remove persistent entity instances, to find entities by their primary key, and to query over entities.

[https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html](EntityManager)

JPA provides CreateNamedQueries, createQuery, Criteria API under javax.persistence.

It also provides Annotation like @Entity,@Id.

EntityManagerFactory is initialized via persistence unit(persistence.xml which has name="LOCAL_PERSISTENCE").

EntityManager instance is achieved via EntityManagerFactory.

`Ex : `

`EntityManagerFactory emf =Persistence.createEntityManagerFactory("testPersistenceUnit");`

`EntityManager entityManager = emf.createEntityManager();`

`entityManager.getTransaction().begin();`

References : [logic big](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/jpa-kickstart/)

Entity - Persistance Object which represents the table in the DB.It contains name where we can query db using this name.
Ex : @Entity(name = "Student")

By default database table is mapped by the entity name (as stated above). If table and entity name cannot be same then we can use @Table (along with @Entity).
