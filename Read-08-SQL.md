SQL - structured query language
This is a language designed to allow both technical and non technical users query, manipulate, and transform data. 

SELECT statements - or also known as queries. This declares what data we are looking for, where to find it and how to transform it. 

SELECT column, another_column, …
FROM mytable;

And for all of the data use this 

SELECT * 
FROM mytable;


Operator	                            Condition	                              SQL Example
=, !=, < <=, >, >=	                Standard numerical operators	           col_name != 4
BETWEEN … AND …	              Number is within range of two values (inclusive)	   col_name BETWEEN 1.5 AND 10.5
NOT BETWEEN … AND …	Number is not within range of two values (inclusive)	   col_name NOT BETWEEN 1 AND 10
IN (…)	                                Number exists in a list	                   col_name IN (2, 4, 6)
NOT IN (…)	                     Number does not exist in a list	           col_name NOT IN (1, 3, 5)
