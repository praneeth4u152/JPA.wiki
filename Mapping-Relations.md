One to One Mapping

Object has references to another Object means object which has the reference is known as source object (owner of the relationship) , whereas, the object which is being referenced is known as target object. Singl Entry in TABLE 1 has foreign key relation to Single entry in TABLE 2

References : [Logic](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one/)

Join Table : intermediate table to persist the foreign-key/primary-key mapping. To achieve that we have to use @JoinTable annotation on the source (owner) entity side.

Ex :

 @JoinTable(name = "MY_JOIN_TABLE",joinColumns = {
            @JoinColumn(name = "ENTITYA_FK", referencedColumnName = "myIdA")
            },
            inverseJoinColumns = {
                    @JoinColumn(name = "ENTITYB_FK", referencedColumnName = "myIdB", unique = true)
            }
    )
References : [Logic](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one-join-table/)

Bi-Directional :

Even the target Entity can referred to the Source Entity.

Need to use MappedBy part of @OnetoOne and should be used on the Target Entity

Ex : @OneToOne(mappedBy = "refEntityB")

References : [LogicBig](http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-one-bidirectional/)

Many to One

Many-to-one association : a source entity has a reference of multiple target entities (the target entity), this is similar to One to One mapping but we will have multiple target entities instead of only one target entity . Entity refers to one row in DB table . To establish this relationship, @ManyToOne annotation is used in the source entity class. It is placed on the filed/property of the target entity. Multiple entries in TABLE 1 has foreign key relation to single entry in TABLE 2
https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/many-to-one.html

One to Many

In this single entry in TABLE 1 has multiple references in TABLE 2 wrt JPA/Hibernate an entity has to maintain collection of reference of another entity . to map OneToMany we use @OneToMany annotation and @JoinColumn if column is defined on collection property of another entity
@OneToMany

    private List<EntityB> entityBList;
https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-many.html

Many to Many

In this multiple entries in TABLE 1 has reference to multiple entries in TABLE 2 and vice versa For example we have table READER and SUBSCRIPTION . in many to many there will be intermediate table gets created to join many to many relation btw 2 tables
In the source table i.e. READER mention anotation @ManyToMany and @JoinTable.

 @ManyToMany(cascade=CascadeType.ALL)
    @JoinTable(name="READER_SUBSCRIPTIONS", joinColumns={@JoinColumn(referencedColumnName="ID")}
                                        , inverseJoinColumns={@JoinColumn(referencedColumnName="ID")})  
    private Set<SubscriptionEntity> subscriptions;
In the target table i.e. SUBSCRIPTION include @ManyToMany annotation to the source reference @ManyToMany(mappedBy="subscriptions")

    private Set<ReaderEntity> readers;
https://howtodoinjava.com/hibernate/hibernate-many-to-many-mapping-using-annotations/

https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-many-bidirectional.html