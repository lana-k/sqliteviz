# Multiple CSV, JSON or NDJSON file import

Sometimes it's useful to import several files as tables in one database. For
example, to be able to `JOIN` them in SQL.

In sqliteviz you can not only create a database from a CSV, JSON or NDJSON file, but also add
another table from CSV, JSON or NDJSON to the existing database.

- Click ![](./img/add-csv.svg) icon in the schema panel on `Workspace`
  page
- Choose a file
- Import it with `import` dialog.

## Join two imported tables

Download these two sample files for a fictional food hub:
[received lots](https://spreadsheettoapp.ai/examples/food-hub/received-lots.csv)
and [buyer allocations](https://spreadsheettoapp.ai/examples/food-hub/buyer-allocations.csv).
Open the received-lots file and enter `received` as the table name in the import
dialog. From the workspace, add the buyer-allocations file using the steps above
and enter `allocations` as its table name. For each file, keep **Use first row as
column headers** selected, then click **Import** followed by **Finish**.

Two producers use the lot number `LOT-17` for carrots. Join on the producer,
item and lot together so that a buyer allocation matches the right delivery.
Open the SQL editor and run this query:

```sql
SELECT r.producer_id, r.item_id, r.lot, r.received_cases,
       SUM(a.allocated_cases) AS allocated_cases
FROM received AS r
JOIN allocations AS a
  ON a.producer_id = r.producer_id
 AND a.item_id = r.item_id
 AND a.lot = r.lot
WHERE a.scenario = 'same-total'
GROUP BY r.producer_id, r.item_id, r.lot, r.received_cases
ORDER BY r.producer_id, r.item_id, r.lot;
```

The result has three rows. For `JUN-01` and `LOT-17`, the query shows 24
received cases and 25 allocated cases. Joining on `lot` alone would match four
carrot allocations to both producers and inflate the allocated quantities.
