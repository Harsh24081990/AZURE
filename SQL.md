### Getting all the tables present:

-- see all the table present along with column names
``` sql
SELECT * FROM INFORMATION_SCHEMA.COLUMNS
--WHERE TABLE_NAME = 'customer';
```
-- see all the tables present
```sql
SELECT * FROM INFORMATION_SCHEMA.TABLES
--WHERE TABLE_NAME = 'customer';
```

### Create table
```sql
CREATE TABLE employee (
    id INT PRIMARY KEY,       -- ID column as primary key
    name NVARCHAR(100),       -- Name column with a maximum of 100 characters
    age TINYINT,              -- Age column as integer
    salary DECIMAL(10, 2),    -- Salary column with decimal type (10 digits, 2 after decimal)
    address NVARCHAR(255)     -- Address column with a maximum of 255 characters
);
```
```sql
--> `TINYINT`  : Storage_Size: 1 byte (8 bits)   : Range: 0 to 255
--> `SMALLINT` : Storage_Size: 2 bytes (16 bits) : Range: -32,768 to 32,767
--> `INT`      : Storage_Size: 4 bytes (32 bits) : Range: -2,147,483,648 to 2,147,483,647
```
