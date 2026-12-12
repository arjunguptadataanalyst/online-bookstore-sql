# Online bookstore inventory analysis in SQL Server

**Arjun Gupta · [Arjun Analyst](https://arjunguptadataanalyst.github.io/) · [Read the inventory case study](https://arjunguptadataanalyst.github.io/online-bookstore-sql.html)**

Which titles should the stock team check first? I compared the quantity ordered for each book with the stock figure in the catalogue. **30 of 500 titles** had more copies ordered than listed in stock. Those differences add up to **233 copies**.

![Book 491 had 20 copies ordered and 2 listed in stock, the largest gap among 30 titles flagged for review.](preview.svg)

## Why the join matters

The 500 orders cover 317 distinct books and total 2,697 copies. Joining orders to the catalogue repeats the stock value every time a book appears on an order. Adding those repeated values would overstate stock.

I grouped demand by book ID and compared each total against one stock figure. A left join kept the 183 titles with no orders in the full inventory report. The final query isolates the gaps and uses window functions to return the overall count and quantity alongside each title.

| Book ID | Listed stock | Copies ordered | Gap |
| --- | ---: | ---: | ---: |
| 491 | 2 | 20 | 18 |
| 307 | 7 | 23 | 16 |
| 288 | 9 | 23 | 14 |

Orders span 9 December 2022 to 7 December 2024. The catalogue has no stock count date or delivery history. I would check both before treating any gap as a shortage.

## Explore the project

- [SQL Server script](analysis.sql) includes table definitions, primary and foreign keys, CSV imports, the exercise queries and the inventory review.
- [20 practice questions](questions.txt) cover customers, sales, genre, pricing and stock.
- [Books.csv](Books.csv), [Customers.csv](Customers.csv) and [Orders.csv](Orders.csv) each contain 500 rows.

![Book_ID joins Books to Orders. Customer_ID joins Customers to Orders.](schema.jpg)

## Reproduce the results

1. Download and extract the repository on a Windows machine running SQL Server 2017 or later. Keep the CSV files together with LF line endings. The SQL Server service needs read access to this folder.
2. Create a new, empty database called `BookstorePractice` with a case-insensitive collation. Use a login that can create tables and bulk-import data.
3. Open PowerShell in the extracted folder and run the following command with the SQL Server command-line tools. Change `localhost` if your instance has a different name.

```powershell
sqlcmd.exe -S localhost -d BookstorePractice -E -b -v DataDir="$PWD" -i .\analysis.sql
```

The script checks for existing tables before loading. The final result should contain 30 rows, with book 491 first. To repeat the import, choose another empty practice database.

## Data and publication notes

This personal project uses a practice dataset. The public copy uses replacement IDs for customers and orders, substitutes labels for names, authors and cities, and leaves phone and email fields blank. Book IDs, quantities, stock and monetary values are unchanged. I adapted the original exercise script for a configurable import directory, cumulative customer spending and a separate inventory check.
