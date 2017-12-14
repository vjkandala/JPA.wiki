One to One Mapping

Object has references to another Object means object which has the reference is known as source object (owner of the relationship) , whereas, the object which is being referenced is known as target object.

References : [Logic Big](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one/)

***

Join Table : 
intermediate table to persist the foreign-key/primary-key mapping. To achieve that we have to use @JoinTable annotation on the source (owner) entity side.

Ex :
 @JoinTable(name = "MY_JOIN_TABLE",
           joinColumns = {`
                  @JoinColumn(name = "ENTITYA_FK", referencedColumnName = "myIdA")
          },
           inverseJoinColumns = {
                 @JoinColumn(name = "ENTITYB_FK", referencedColumnName = "myIdB", unique = true)
           }
  )
***


References : [Logic Big](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one-join-table/)

***

Bi-Directional : 

Even the target Entity can referred to the Source Entity.

Need to use MappedBy part of @OnetoOne and should be used on the Target Entity

Ex :  @OneToOne(mappedBy = "refEntityB")

References : [LogicBig](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one-bidirectional/)

***