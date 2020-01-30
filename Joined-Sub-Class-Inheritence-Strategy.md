https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/joined-table-inheritance/images/overview.png

In this we use @Inheritence and @DiscriminatorColumn and @DiscriminatorValue in SUper and Sub classes . Where as while saving data ID field of super class is saved in sub class tables .

@Inheritance(strategy = InheritanceType.JOINED)
@Entity
@DiscriminatorColumn(name = "EMP_TYPE")
public class Employee {
  @Id
  @GeneratedValue
  private long id;
  private String name;
    .............
}


@Entity
@DiscriminatorValue("F")
@Table(name = "FULL_TIME_EMP")
public class FullTimeEmployee extends Employee {
  private int salary;
    .............
}

@Entity
@DiscriminatorValue("P")
@Table(name = "PART_TIME_EMP")
public class PartTimeEmployee extends Employee {
  private int hourlyRate;
    .............
}