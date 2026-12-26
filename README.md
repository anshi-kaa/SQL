
# SQL Practice Exercises

A collection of SQL queries solving real-world business scenarios, covering joins, set operators, filtering, and string cleaning.

## Queries Included

1. **Orders Since Price Change (`LEFT JOIN`)** – Retrieves all orders on or after `2021-04-05` along with customer details without dropping unmatched orders.
2. **Employees Without Orders (`LEFT JOIN` + `IS NULL`)** – Uses the anti-join pattern to find employees who haven't handled any current orders, sorted by highest salary.
3. **Thank-You Dinner Invite List (`UNION`)** – Combines customers from the USA, Sales department employees, and customers with delivered orders into a deduplicated list.
4. **New Products Tried This Year (`EXCEPT`)** – Compares current orders against archived orders to identify first-time product purchases per customer.
5. **Data Quality Check (`TRIM`)** – Flags orders linked to customer names containing leading or trailing whitespace.
