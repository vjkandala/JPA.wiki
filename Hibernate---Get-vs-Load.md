
session.get(entityClass, Id) -- Call the DB and fully initialized object, if the id not found in database throws null.

Empployee employee = session.load(entityClass, Id) -- Returns the Proxy objects and query will be fired only when 
                     employee.getName() fired.

https://www.youtube.com/watch?v=W6vPLnoraqM