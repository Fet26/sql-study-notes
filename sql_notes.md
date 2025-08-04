SQL INJECTIONS:

' OR 1=1 --
' UNION SELECT NULL, NULL, NULL --
' OR 'a'='a
admin' –
admin' --
admin' #
admin'/*
' or 1=1--
' or 1=1#
' or 1=1/*
') or '1'='1--
') or ('1'='1--


ORDER OF THE CLAUSE:

USE sql_store

SELECT*

FROM customers
WHERE customer_id = 1
ORDER BY first_name

COMMENT:  ‘--’
– ORDER BY first_name

SELECT ALL COLUMN:
Asterisk ‘*’

BEST PRACTICE for LONG QUERY:
SELECT 
	last_name, 
	first_name, 
	points, 
    	(points + 10) * 100 AS 'discount factor'

ARITHMETIC:
(points + 10) * 100 AS 'discount factor'

TO RETRIEVE DATA WITHOUT DUPLICATES
SELECT DISTINCT state
FROM customers

LIST OF COMPARISON OPERATORS:
>(greater than)
>=(greater than or equal to)
<(less than)
<=(lessr than or equal to)
!=(not equal)
<>(not equal)

SAMPLE OF APPLYING THE COMPARISON OPERATOR:

1. 
SELECT *

FROM customers
WHERE birth_date > '1990-01-01'


2. 
SELECT *

FROM orders
WHERE order_date >= '2019-01-01'

LOGICAL OPERATOR:

ORDER: 

AND(executed first)
OR

SAMPLE OF APPLYING THE LOGICAL OPERATOR:


1.
SELECT *

FROM customers
WHERE birth_date >= '1990-01-01' OR points > 1000 AND 
	state = 'VA'

2. 
SELECT *

FROM customers
WHERE NOT birth_date >= '1990-01-01' OR points > 1000 

3.
SELECT *

FROM customers
-- WHERE birth_date <= '1990-01-01' AND points <= 1000 (SAME WITH NOT OPERATION - NEGATING)
WHERE NOT (birth_date > '1990-01-01' OR points > 1000 )

4. 
SELECT 
	*, 
	unit_price * quantity AS 'total_price'

FROM order_items
WHERE order_id = 6 AND unit_price * quantity > 30


SAMPLE OF APPLYING THE IN OPERATOR:

1.
SELECT *
FROM customers
WHERE state IN ('VA', 'FL', 'GA')

2.
SELECT *
FROM products
WHERE quantity_in_stock NOT IN (49, 38, 72)


SAMPLE OF APPLYING THE BETWEEN OPERATOR:


1.
SELECT *
FROM customers
WHERE points >= 1000 AND points <=3000
Is the same as:

SELECT *
FROM customers
WHERE points BETWEEN 1000 AND 3000

2.
SELECT *
FROM customers
WHERE birth_date BETWEEN '1990-01-01' AND '2000-01-01'

SAMPLE OF APPLYING THE LIKE OPERATOR:

1.b is the start of the last name
SELECT *
FROM customers
WHERE last_name LIKE 'b%'

2.brush is the start of the last name
SELECT *
FROM customers
WHERE last_name LIKE 'brush%'

3.last name has letter b regardless of order
SELECT *
FROM customers
WHERE last_name LIKE '%b%’

4. Y is the 6th letter of the last name
SELECT *
FROM customers
WHERE last_name LIKE '_____y'

5.b is the 1st letter and y is the 6th letter of the last name
SELECT *
FROM customers
WHERE last_name LIKE 'b____y'

6. Address with trail and avenue and phone numbers ending in 9 and not 9
SELECT *
FROM customers
-- WHERE address LIKE '%trail%' OR address LIKE '%avenue%'
-- WHERE phone LIKE '%9'
WHERE phone NOT LIKE '%9'


SAMPLE OF APPLYING THE REGEXP OPERATOR:


1.’b’ means the last name must have the ‘’b’’ in the string regardless of order
SELECT *
FROM customers
WHERE last_name REGEXP 'b'


2.^ means the last name must have the ‘’field’’ as first texts in the string
SELECT *
FROM customers
WHERE last_name REGEXP '^field'

3.$ means the last name must have the ‘’field’’ as last texts in the string
SELECT *
FROM customers
WHERE last_name REGEXP 'field$'

4.| means multiple search patterns
SELECT *
FROM customers
WHERE last_name REGEXP 'field$|mac|rose'

5.[gim] brackets means, letter g or i or m should be present BEFORE letter e in the last name
SELECT *
FROM customers
WHERE last_name REGEXP '[gim]e'

6.[gim] brackets means, letter g or i or m should be present AFTER letter e in the last name
SELECT *
FROM customers
WHERE last_name REGEXP 'e[gim]'

7.[a-h] brackets means, whichever letter from a-h should be present BEFORE letter e in the last name
SELECT *
FROM customers
WHERE last_name REGEXP '[a-h]e'

8.Exercises
SELECT *
FROM customers
#WHERE first_name REGEXP 'elka|ambur'
#WHERE last_name REGEXP 'ey$|on$'
#WHERE last_name REGEXP '^my|se'
WHERE last_name REGEXP 'b[ru]'


SAMPLE OF APPLYING IS NULL OPERATOR:


1. Orders that are not shipped yet
SELECT *
FROM orders
WHERE shipped_date IS NULL












