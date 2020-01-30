https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/single-table-inheritance/images/overview.png

In this DB has only one table

@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
          Used on top of root class

@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@Entity
@DiscriminatorColumn(name = "EMP_TYPE")
public class Employee { //columns refering are different in both sub classess 

-------------------------

@Entity
@DiscriminatorValue("F")
public class FullTimeEmployee extends Employee {

----------------------------------------------
@Entity
@DiscriminatorValue("P")
public class PartTimeEmployee extends Employee {