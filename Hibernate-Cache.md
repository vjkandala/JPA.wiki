
Two Types of Cache 

First Level Cache - Session - Hibernate Provides First Level Cache 

Cache will be stored in the Server and While Firing the query will check whether result exist in the cache otherwise will hit the database.

https://www.youtube.com/watch?v=7yPalDu6gx8&index=17&list=PLsyeobzWxl7qBZtsEvp_n2A7sJs2MpF3r

Second Level Cache - SessionFactory 

Below are the steps to enable second level cache 

Download Dependency -ehCache and Hibernate-ehCache 

@EnableCaching
@Cacheable
@Caching(usage =CacheConcurrentStrategy.READ_ONLY)

https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/cache/annotation/EnableCaching.html

Types of Strategies : 

None 
READ_ONLY - Only Reading then use this.
READ_WRITE - Updating the database then use this.

https://www.youtube.com/watch?v=TCHm1h7rBmo&list=PLsyeobzWxl7qBZtsEvp_n2A7sJs2MpF3r&index=18

