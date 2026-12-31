# Day 8: SQL, pick and filter data

Tool: MySQL Workbench. Data: the same 2,000 sales orders.

##What I learned
- SELECT picks columns, FROM names the table, WHERE filters rows
- Text values go in single quotes: 'North'
- Column names with spaces go in backticks: `Customer Type`
- DISTINCT shows each different value once

Queries
SELECT `Order ID`, Region, Revenue FROM sales;
SELECT * FROM sales WHERE Region = 'North';
SELECT `Order ID`, Product, Revenue FROM sales WHERE Revenue > 3000;
SELECT * FROM sales WHERE Region = 'North' AND `Customer Type` = 'Returning';
SELECT DISTINCT `Customer Type` FROM sales;

Results
- North: 478 orders (matches Excel)
- Orders over $3,000: 241

Mistake I fixed
A typo ('Retuning') returned 0 rows with no error. DISTINCT showed me the real spelling.
