
Every table should have unique values/ primary key which is represented via @Id

GeneratedValue - Main responsible to generate unique keys and define the strategies.If this annotation is not used then application is responsible to populate and manage @Id field values itself.

Ex : @GeneratedValue(strategy = GenerationType.AUTO)

Types of GenerationType - Auto, Sequence, Identity, Table.

Two Types of Keys :

Primary Key - table can have only single columns unique.
Composite key - table can multiple columns unique.



[Logic Big](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/jpa-primary-key/)