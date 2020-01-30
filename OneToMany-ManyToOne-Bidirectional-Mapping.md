@OneToMany mapping exist on Entity where Collection is used and mappedBy is used here and its value is equal to value provided in other entity as a property .

@ManyToOne mapping is kept on Entity where foreign key is maintained and its property name is equal to mappedBy name used in Parent Table.
https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/one-to-many-bidirectional-join-table/images/one-many.png

 @OneToMany(mappedBy = "refEntityA")
  private List<EntityB> entityBList;

 @ManyToOne
  private EntityA refEntityA;        // Here in bi directional OneToMany mapping foreign key exist on target table where ManyToOne mapping is placed

Instead of using foreign key we can have a intermediate table to store foreign keys for that we have to use  @JoinTable annotation on the both sides. ,@JoinCOlumns and @InverseJoinColumns on bothe entities .In this case mappedBy is not required