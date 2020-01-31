This can be managed in Entity classes with help of @Embeddable on the class where comosite primary keys exist and @EmbeddedId on Object placed inside Entity for those class .
When @Embeddable is mentioned it should not be annotated with @Entity

@Entity
public class Task {
  @EmbeddedId
  private CompositeTaskId taskId;

@Embeddable
public class CompositeTaskId implements Serializable {
  private int employeeId;
  private int taskId;

Anther way of creating Composite primary Key

Define a class with composite primary key and annotate wit @IdClass on top of entiy class where it exist physically

public class MyCompositeKeyClass ....{
  //primary key fields
  ......
}
@Entity
@IdClass(MyCompositeKeyClass.class)
public static class MyEntity{
   ......
}