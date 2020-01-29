Entity represents the table and each row in the table represents each instance.

Requirement for Defining Entity Class :

Class should extend Serializable interface.

Class should contain no-org Constructor

Annotated with @Entity

Reference : https://docs.oracle.com/javaee/5/tutorial/doc/bnbqa.html

Why we need serializable ? You need your entities to be Serializable if you need to transfer them over-the-wire (serialize them to some other representation), store them in http session (which is in turn serialized to hard disk by the servlet container), etc.

Just for the sake of persistence, Serializable is not needed, at least with Hibernate. But it is a best practice to make them Serializable.

Reference : https://stackoverflow.com/questions/2020904/when-and-why-jpa-entities-should-implement-serializable-interface

Why we need no org constructor ?

Hibernate, and code in general that creates objects via reflection use Class.newInstance() to create a new instance of your classes. This method requires a public no-arg constructor to be able to instantiate the object.

Reference : https://stackoverflow.com/questions/2935826/why-does-hibernate-require-no-argument-constructor

