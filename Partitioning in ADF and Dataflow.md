### ✅ ADF Copy Activity – Partitioning Options

| Partition Option       | Description                                                             | Best Used For                     |
| ---------------------- | ----------------------------------------------------------------------- | --------------------------------- |
| **None**               | No partitioning, processes data in a single batch                       | Small datasets                    |
| **Physical Partition** | Uses native partitions from the source system (e.g., SQL/Synapse)       | Partitioned tables in DB          |
| **Dynamic Range**      | Splits based on a numeric/date column with start, end, and batch size   | Sequential `id`, `date` fields    |
| **Static Range**       | Manually define multiple WHERE conditions (e.g., `date < '2024-01-01'`) | Known ranges for splitting        |
| **List of Values**     | Creates partitions for each specific column value                       | Categorical fields like `country` |

---

### ✅ ADF Data Flow – Partitioning Options

| Partition Option    | Description                                                      | Best Used For                        |
| ------------------- | ---------------------------------------------------------------- | ------------------------------------ |
| **None**            | Default, system decides how to partition                         | General/default scenarios            |
| **Hash**            | Evenly distributes rows using hash of column(s)                  | Parallel processing, avoid data skew |
| **Round Robin**     | Evenly distributes rows across partitions without using any key  | Simple load balancing                |
| **Key**             | Groups rows with the same key into the same partition            | Aggregations, joins on a key         |
| **Range (Dynamic)** | Automatically splits data based on value range across partitions | Ranged values like `id`, `date`      |
| **Range (Static)**  | Manually define fixed range splits                               | When range intervals are known       |

---

#### Note: 
- HASH --> same key values always go to the same partition.need to select one or more columns whose values will be hashed.
- Round Robin --> Distributes rows evenly in a rotating sequence, ignoring column values. No need to mention column names.
- Key --> Need rto provide keys (column names) we want to grouped in the same partition.

