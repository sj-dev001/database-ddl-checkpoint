DDL Checkpoint
===============

Files added:

- `ddl.sql` — Creates tables `SUPPLIER`, `PRODUCT`, `CUSTOMER`, `ORDERS`, `ORDER_ITEMS` and runs the requested ALTER statements to add `Category` to `PRODUCT` and `OrderDate` (DEFAULT SYSDATE) to `ORDERS`.

How to run (Oracle SQL*Plus):

```bash
sqlplus username/password@DB @ddl.sql
```

Notes:
- DDL uses Oracle types (`VARCHAR2`, `NUMBER`, `DATE`) and `GENERATED ... AS IDENTITY` for primary keys.
- The ALTER statements are included at the end of `ddl.sql` as requested.
