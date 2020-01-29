JPA itself doesn’t provide any implementation classes. The API jar just contains a set of interfaces which you can use to implement your persistence layer. But you can’t use JPA on its own. You need a JPA provider which implements the specification like Hibernate.

JPA has EntityManagerFactory uses entitymanager to persist state of object in DB Hibernate has SessionFactory uses session interface to save/create/delete Objects in DB

JPA has JPQL(Java persistence Query LAnguage) Hibernate has hql(Hibernate Query Language)

https://thoughts-on-java.org/difference-jpa-hibernate-eclipselink/

