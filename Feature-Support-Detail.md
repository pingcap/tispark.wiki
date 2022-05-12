| Feature Support                   | TiSpark 2.4.x | TiSpark 2.5.x | TiSpark master |
| --------------------------------- |---------------|---------------|----------------|
| SQL select without tidb_catalog   | &#10004;      | &#10004;      |                |
| SQL select with tidb_catalog      |               | &#10004;      | &#10004;       |
| SQL delete from with tidb_catalog |               |               | &#10004;       |
| DataFrame append                  | &#10004;      | &#10004;      | &#10004;       |
| DataFrame reads                   | &#10004;      | &#10004;      | &#10004;       |

### View

TiDB starts to support `view` since `tidb-3.0`.

TiSpark currently **does not support** `view`. Users are not be able to observe or access data through `view` with TiSpark.

### Table Partition

`tidb-3.0` supports both `Range Partition` and `Hash Partition`.

TiSpark currently supports `Range Partition` and `Hash Partition`. Users can select data from the `Range Partition` table and the `Hash Partition` table through TiSpark.

In most cases, TiSpark use a full table scan on partition tables. Only in certain cases, TiSpark applies partition pruning. For more details, see [here](./docs/userguide.md).

### Expression Index

`tidb-5.0` supports `Expression Index`.

TiSpark currently supports retrieving data from table with `Expression Index`, but the `Expression Index` will not be used by the planner of TiSpark.