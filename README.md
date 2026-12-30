# Summarizing Bookstore Orders with Single-Row and Group Functions

## Objective
This project uses SQL functions to clean up and summarize data from a bookstore database, which holds books, publishers, customers, and orders. The first four queries join two or more tables and wrap columns in functions that change how the values look, such as capital letters, dates, and text lengths. The last six queries group rows and add totals with GROUP BY, WHERE, HAVING, ROLLUP, and CUBE. Turning raw order records into counts and totals is how businesses answer questions such as which regions buy the most.

## Skills Learned
- Nesting single-row functions such as UPPER, SUBSTR, INITCAP, REPLACE, LENGTH, and NVL
- Formatting dates and numbers with TO_CHAR, ADD_MONTHS, and LAST_DAY
- Joining three tables and calculating totals across joined rows
- Grouping rows with GROUP BY and counting or averaging within each group
- Filtering rows before grouping with WHERE and filtering groups after grouping with HAVING
- Producing subtotals and overall totals with ROLLUP and CUBE

## Tools Used
- Oracle FreeSQL (freesql.com), where the queries were written and run
- Claude, a generative AI assistant, used for explanations of the questions

## Steps

### Part 1: Nested Functions in a Two-Table Join
This query joins BOOKS and PUBLISHER on the publisher ID. It shows the first 10 letters of each book title in capital letters, next to the publisher name, which is formatted with INITCAP. The second screenshot shows the sysdate check.

![Ref 1: Query joining BOOKS and PUBLISHER, showing the first 10 letters of each title in capitals and the publisher name in title case.](images/ref1.png)
*Ref 1: Query joining BOOKS and PUBLISHER, showing the first 10 letters of each title in capitals and the publisher name in title case.*

![Ref 2: Sysdate check run after the first query.](images/ref2.png)
*Ref 2: Sysdate check run after the first query.*

### Part 2: Calculating Line Totals
This query joins ORDERITEMS and BOOKS using the ISBN column. It calculates each line total as the paid price times the quantity, uses NVL to treat a missing price as zero, rounds the result, and formats it as a dollar amount with TO_CHAR. Each row shows an order, a book, and what that line cost.

![Ref 3: Query joining ORDERITEMS and BOOKS with USING, showing order number, ISBN, title, and formatted line total.](images/ref3.png)
*Ref 3: Query joining ORDERITEMS and BOOKS with USING, showing order number, ISBN, title, and formatted line total.*

![Ref 4: Sysdate check run after the line total query.](images/ref4.png)
*Ref 4: Sysdate check run after the line total query.*

### Part 3: Dates and Names in a Customer Join
This query joins CUSTOMERS and ORDERS. It shows each customer's last name in title case and the order number. It also shows the last day of the month that falls one month after the ship date, using ADD_MONTHS and LAST_DAY. Orders that have not shipped show as null.

![Ref 5: Query joining CUSTOMERS and ORDERS, showing last names in title case, order numbers, and the month-end date one month after shipping, with null values for unshipped orders.](images/ref5.png)
*Ref 5: Query joining CUSTOMERS and ORDERS, showing last names in title case, order numbers, and the month-end date one month after shipping, with null values for unshipped orders.*

![Ref 6: Sysdate check run after the date query.](images/ref6.png)
*Ref 6: Sysdate check run after the date query.*

### Part 4: Text Cleanup in a Publisher Join
This query joins BOOKS and PUBLISHER. It removes the abbreviation INC from each publisher name with REPLACE, then formats the result in title case. It also counts the letters in each category name after removing spaces, and shows the ISBN.

![Ref 7: Query joining BOOKS and PUBLISHER, showing cleaned publisher names, the length of each category name without spaces, and the ISBN.](images/ref7.png)
*Ref 7: Query joining BOOKS and PUBLISHER, showing cleaned publisher names, the length of each category name without spaces, and the ISBN.*

![Ref 8: Sysdate check run after the text cleanup query.](images/ref8.png)
*Ref 8: Sysdate check run after the text cleanup query.*

### Part 5: Grouping Orders by State
This query uses one table, ORDERS. It groups the rows by ship state and counts the orders in each state. Some orders have no ship date, so they are included in these counts.

![Ref 9: Query grouping ORDERS by ship state and counting orders, showing nine states with their order counts.](images/ref9.png)
*Ref 9: Query grouping ORDERS by ship state and counting orders, showing nine states with their order counts.*

![Ref 10: Sysdate check run after the GROUP BY query.](images/ref10.png)
*Ref 10: Sysdate check run after the GROUP BY query.*

### Part 6: Adding WHERE to the Grouped Query
I added a WHERE clause that keeps only orders with a ship date. The query now counts only shipped orders for each state. The results show eight states, fewer than the grouped query in Part 5, because unshipped orders are removed first.

![Ref 11: Query with WHERE on ship date and GROUP BY ship state, showing eight states with shipped order counts.](images/ref11.png)
*Ref 11: Query with WHERE on ship date and GROUP BY ship state, showing eight states with shipped order counts.*

![Ref 12: Sysdate check run after the WHERE query.](images/ref12.png)
*Ref 12: Sysdate check run after the WHERE query.*

### Part 7: Adding HAVING to the Grouped Query
I added a HAVING clause to the query from Part 6. HAVING filters the groups after they are counted, so this query shows only the states that received at least two shipped orders. The results show five states.

![Ref 13: Query with WHERE, GROUP BY, and HAVING COUNT of at least 2, showing five states with their shipped order counts.](images/ref13.png)
*Ref 13: Query with WHERE, GROUP BY, and HAVING COUNT of at least 2, showing five states with their shipped order counts.*

![Ref 14: Sysdate check run after the HAVING query.](images/ref14.png)
*Ref 14: Sysdate check run after the HAVING query.*

### Part 8: Three Tables with GROUP BY, WHERE, and HAVING
This query joins CUSTOMERS, ORDERS, and ORDERITEMS. It keeps only shipped orders, groups them by state, and keeps only states where the total of paid price times quantity is more than 100. For each state, it counts the distinct shipped orders and the total sales.

![Ref 15: Query joining three tables with WHERE and GROUP BY, with HAVING keeping states whose total sales are over 100, showing shipped order counts and total sales.](images/ref15.png)
*Ref 15: Query joining three tables with WHERE and GROUP BY, with HAVING keeping states whose total sales are over 100, showing shipped order counts and total sales.*

![Ref 16: Sysdate check run after the three-table query.](images/ref16.png)
*Ref 16: Sysdate check run after the three-table query.*

### Part 9: Subtotals with GROUP BY ROLLUP
This query joins PUBLISHER and BOOKS. It groups by publisher and category with ROLLUP, which adds a subtotal row for each publisher and an overall total row. It counts the books and calculates the average retail price with TO_CHAR formatting. The results are sorted by publisher and category.

![Ref 17: Query using GROUP BY ROLLUP on publisher and category, showing book counts and average retail prices with subtotal rows.](images/ref17.png)
*Ref 17: Query using GROUP BY ROLLUP on publisher and category, showing book counts and average retail prices with subtotal rows.*

![Ref 18: Sysdate check run after the ROLLUP query.](images/ref18.png)
*Ref 18: Sysdate check run after the ROLLUP query.*

### Part 10: Totals with GROUP BY CUBE
This query uses the same join and columns as Part 9, but groups with CUBE instead of ROLLUP. CUBE adds subtotals for every combination of publisher and category, so it also shows totals for each category across all publishers.

![Ref 19: Query using GROUP BY CUBE on publisher and category, showing book counts and average retail prices with subtotals for each combination.](images/ref19.png)
*Ref 19: Query using GROUP BY CUBE on publisher and category, showing book counts and average retail prices with subtotals for each combination.*

![Ref 20: Sysdate check run after the CUBE query.](images/ref20.png)
*Ref 20: Sysdate check run after the CUBE query.*

### Part 11: Reflection on Using AI
I used Claude for this assignment because several questions were hard to picture with my own tables. It was most helpful when I asked for a step-by-step explanation of what a question wanted, and then a step-by-step explanation of the reference query. That let me apply the pattern to my own data. It was less helpful and sometimes misleading when it used commands that were not taught in class or that FreeSQL could not run. I checked each query against the class PowerPoint, ran it on my own tables in FreeSQL, and confirmed that the output matched the question. I rejected any SQL that used material we had not covered. Next time, I would ask for an explanation of the question before asking for a reference query.
