

## 기타 메모
- SET NULL :A foreign key with "set null on delete" means that if a record in the parent table is deleted, then the corresponding records in the child table will have the foreign key fields set to null. The records in the child table will not be deleted.

- CASCADE : Delete or update the row from the parent table, and automatically delete or update the matching rows in the child table. ... If an ON UPDATE CASCADE or ON DELETE CASCADE subclause is only defined for one FOREIGN KEY clause, cascading operations fail with an error.2015. 3. 18.