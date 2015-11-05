``## Q 1 Data types used in SQL??
The following table lists the general data types in SQL:

##Data type and Description
###CHARACTER(n)	         
   Character string. Fixed-length n
###VARCHAR(n) or
###CHARACTER VARYING(n)	   
 Character string. Variable length. Maximum length n
###BINARY(n)	          
  Binary string. Fixed-length n
###BOOLEAN	                
    Stores TRUE or FALSE values
###VARBINARY(n) or BINARY VARYING(n)         
   Binary string. Variable length. Maximum length n
###INTEGER(p)	        
     Integer numerical (no decimal). Precision p
###SMALLINT	             
Integer numerical (no decimal). Precision 5
###INTEGER	                     
Integer numerical (no decimal). Precision 10
###BIGINT	                     
Integer numerical (no decimal). Precision 19
###DECIMAL(p,s)

Exact numerical, precision p, scale s. Example: decimal(5,2) is a number that has 3 digits before the decimal and 
2 digits after the decimal
###NUMERIC(p,s)
Exact numerical, precision p, scale s. (Same as DECIMAL)
###FLOAT   
A floating number in base 10 exponential notation. The size argument for this type consists of a single number specifying the minimum precision

###DATE	
Stores year, month, and day values
###TIME
Stores hour, minute, and second values
###TIMESTAMP	
Stores year, month, day, hour, minute, and second values.

## Q 2 DDL (Data Definition Language) vs DML (Data Manipulation Language)??
###Data Definition Language (DDL) statements are used to define the database structure or schema.
###Some examples:

 1. CREATE - to create objects in the database
 
' (CREATE TABLE <table name> '

'<attribute name 1> <data type 1>,'

       ' <attribute name n> <data type n>;'

2.ALTER - alters the structure of the database

'ALTER TABLE <table name>' 

 'ADD CONSTRAINT <constraint name> '

'PRIMARY KEY <attribute list>;'

3. DROP - delete objects from the database
 
'DROP TABLE <table name>;'

###Data Manipulation Language (DML)

 statements are used for managing data within schema objects. Some examples:

 1. SELECT - retrieve data from the a database 
Select *
or select std.roll,std.name etc etc
 2. INSERT - insert data into a table UPDATE - updates existing data within a table

'INSERT INTO <table name>
WHERE <value 1>, ... <value n>;'

 3. DELETE - deletes all records from a table, the space for the records remain.

'DELETE FROM <table_name>
   WHERE <condition>;'

4.Update - statement is used to change values that are already in a table.

'UPDATE FROM <table_name>
   WHERE <condition>;"'
     