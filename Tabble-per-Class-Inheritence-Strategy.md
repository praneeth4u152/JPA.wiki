https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/table-per-class-inheritance/images/overview.png

In this super class and sub class will have different tables and columns of super class will be repeated in sub class as well in DB

No need to use @DiscriminatorColumn and @DiscriminatorValue

@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
@Entity
public class Employee {
  @Id
  @GeneratedValue
  private long id;
  private String name;
    .............
}


@Entity
@Table(name = "FULL_TIME_EMP")
public class FullTimeEmployee extends Employee {
  private int salary;
    .............
}


@Entity
@Table(name = "PART_TIME_EMP")
public class PartTimeEmployee extends Employee {
  private int hourlyRate;
    .............
}