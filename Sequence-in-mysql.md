# Sequence in mysql
* In MySQL, a sequence is a database object used to generate unique numeric values. 

* It generates a sequence of numbers according to the defined specifications. 

* Sequences are often used to provide unique identifiers for rows in database tables, especially when auto-incrementing primary keys are not suitable or not available.

* Used to create Primary Key Values.

# Syntax

CREATE SEQUENCE sequence_name

START WITH initial_value

INCREMENT BY increment_value

MINVALUE minimum value

MAXVALUE maximum value

CYCLE|NOCYCLE ;

INSERT into table_name VALUES (sequence_name.nextval);
