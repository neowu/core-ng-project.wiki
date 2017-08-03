# Design
One design principle of coreng is not twisting underlying driver api but providing facility. So the general design of Database access is based on directly JDBC mapping.
Allow user perceive how app interacts with DB via JDBC calls, this enables us not only precise control of performance and also adding advanced JDBC feature easier if needed.

Repository<T> is mainly syntax sugar, helps to generate essential SQL statement via annotations.

# Config
In module, to register entity
```
db().repository(Entity.class);
```
Then in other class, it can inject Repository via
```
@Inject
Respository<Entity> entityRepository;
``` 
