GenerationType.SEQUENCE : generates primary key using sequence in table
GenerationType.IDENTITY : There is in built sequence generation strategy to db if supported instead of using external primary key
GenerationType.TABLE :  Primary column is fille by a seperate table vale.
GenerationType.AUTO : Selects appropriate mechanism based on environment used and it is default 

https://www.concretepage.com/hibernate/generatedvalue-strategy-generationtype-table-hibernate
http://www.logicbig.com/tutorials/java-ee-tutorial/jpa/jpa-primary-key/