
Difference between SQL VS HQL ? 

SQL - session.createNativeQuery("select * from student") --> Returns ResultSet -- student is table name
HQL - session.createQuery("from Student") --> Returns List of Object. --- Student is class name 
      ex : Select rollNo from Student -- rollNo property, Student is className



