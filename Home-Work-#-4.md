## Q 1 Data types used in SQL??
The following table lists the general data types in SQL:

##Data type	          ##Description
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

 2. ALTER - alters the structure of the database 

 3. DROP - delete objects from the database

 4. TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed.

 5. COMMENT - add comments to the data dictionary

 6. RENAME - rename an object
