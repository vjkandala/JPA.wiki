
EntityManager is the starting point for JPA for storing, retrieving, updating or removing entities from the database.

EntityManager can be used in following two ways:

1. Container Managed Entity Manager 

2. Application Managed Entity Manager

`Persistent Unit - Refers to the Persistent.xml`
`Persistant Context - entity used to initiate persistent context `
`EntityManagerFactory - initialized via Persistent unit `
`EntityManager - initialized via EntityManagerFactory`

Ex : 

`EntityManagerFactory emf = Persistence.createEntityManagerFactory("testPersistenceUnit");`
`EntityManager entityManager = emf.createEntityManager();`
 
References : [Logic Big](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/entity-context/)

