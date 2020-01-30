https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/many-to-many-bidirectional/images/many-to-many.png

In this we use a collection inbothe entities 

 @ManyToMany
  private List<EntityB> entityBList;

@ManyToMany
  private List<EntityA> entityAList;

In this case an intermediate table is created to maintain the relation