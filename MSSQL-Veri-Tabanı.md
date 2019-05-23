Snapsot'lı database oluşturma query: 

```sql 
CREATE DATABASE campus COLLATE Turkish_CI_AS

ALTER DATABASE campus SET allow_snapshot_isolation ON
ALTER DATABASE campus SET SINGLE_USER WITH ROLLBACK IMMEDIATE
ALTER DATABASE campus SET read_committed_snapshot ON
ALTER DATABASE campus SET MULTI_USER

SELECT is_read_committed_snapshot_on, snapshot_isolation_state_desc,snapshot_isolation_state FROM sys.databases WHERE name='deneme'
`````