Delete permits from recent sources:
```
BEGIN TRANSACTION;
DELETE from smart.permits where source_id > 263;
DELETE from smart_private.users_sources where source_id > 263;
DELETE from smart.sources where id > 263;
COMMIT;
```