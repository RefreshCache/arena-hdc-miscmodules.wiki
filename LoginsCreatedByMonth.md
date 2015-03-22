```sql
SELECT DATENAME(YEAR, sl.date_created) + ' ' + CAST(DATENAME(MONTH, sl.date_created) AS NVARCHAR(3)) AS 'Date',COUNT(*) AS 'Count'
   FROM secu_login AS sl
   GROUP BY DATENAME(YEAR, sl.date_created) + ' ' + CAST(DATENAME(MONTH, sl.date_created) AS NVARCHAR(3))
   ORDER BY 'Date'
```