
Session Factory - Collection of session, and It's Immutable and Thread Safe. Interacting with the configuration.

https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/SessionFactory.html

Session - Perform all basic crud operation in particular session and by the beginning and lifecycle of a Session is bounded end of a logical transaction

https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/Session.html

`SessionFactory sessionFactory = new Configuration().configure().buildSessionFactory();`
`Session session = sessionFactory.openSession();`
`Transaction transaction = session.beginTransaction();`
`session.save(entityPersistent);`
`transaction.commit();`
`session.close();`

