https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/table-per-class-inheritance/images/overview.png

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