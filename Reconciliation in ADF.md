## How to do data reconciliation between source and target in ADF ?

In an **Azure Data Factory (ADF)** pipeline, **data reconciliation** between the source and target involves ensuring that the data loaded from the source system matches the data that has been ingested into the target system (e.g., databases, data lakes). Data reconciliation typically includes checking the row counts, column-level validation, and checking for data integrity after loading. Here are several approaches to perform data reconciliation between the source and target in ADF:

### **1. Row Count Comparison**
One common and straightforward method of data reconciliation is comparing the row counts between the source and target.

#### Steps:
1. **Execute SQL Queries**: Use the `Lookup` activity or `Stored Procedure` activity in ADF to run SQL queries on both the source and target systems to get the row count.
2. **Compare Row Counts**: Use an `If Condition` activity to compare the row count retrieved from the source to the row count retrieved from the target.
3. **Error Handling**: If the row counts don’t match, you can configure a failure path or send notifications using an `Email` or `Logic App` integration to inform the stakeholders about the mismatch.

#### Example:
- Use a `Lookup` activity to run the following query on the **source** system:
    ```sql
    SELECT COUNT(*) AS SourceRowCount FROM SourceTable;
    ```
- Use another `Lookup` activity to run a similar query on the **target** system:
    ```sql
    SELECT COUNT(*) AS TargetRowCount FROM TargetTable;
    ```
- Use an `If Condition` activity to compare the results (`SourceRowCount == TargetRowCount`).

### **2. Column-Level Validation**
In addition to row count reconciliation, you may also want to ensure that the data in specific columns matches between the source and the target.

#### Steps:
1. **Extract Columns**: Use `Lookup` activities or `Data Flow` activities to extract specific columns from both the source and the target.
2. **Compare Columns**: Use a `Data Flow` or `Stored Procedure` to perform column-level validation (e.g., matching specific key fields or aggregations like sums).
3. **Action on Mismatch**: If there’s a mismatch, you can take corrective actions like triggering another ADF activity to reprocess the data, or sending an alert via an email or a Logic App.

#### Example:
- For a specific column validation, you can run the following query on both the source and target:
    ```sql
    SELECT SUM(AmountColumn) AS TotalAmount FROM SourceTable;
    ```
    ```sql
    SELECT SUM(AmountColumn) AS TotalAmount FROM TargetTable;
    ```
- Compare the totals using an `If Condition` activity in the pipeline to check if they match.

### **3. Hash/Checksum-Based Validation**
You can implement a more sophisticated data reconciliation using hash or checksum comparisons to ensure that data integrity is maintained between the source and the target.

#### Steps:
1. **Create a Hash or Checksum**: Generate a hash (e.g., MD5 or SHA256) for each row or for critical columns (such as keys or data aggregates) in both the source and target.
2. **Compare Hash Values**: Use a `Data Flow` or a `Stored Procedure` to compare the hash values from the source and the target.
3. **Handle Differences**: If the hash values don’t match, take corrective action such as reloading the data or triggering an alert.

#### Example:
In SQL:
- On **source**:
    ```sql
    SELECT CHECKSUM_AGG(BINARY_CHECKSUM(*)) AS SourceHash FROM SourceTable;
    ```
- On **target**:
    ```sql
    SELECT CHECKSUM_AGG(BINARY_CHECKSUM(*)) AS TargetHash FROM TargetTable;
    ```

Compare the hash results in ADF using an `If Condition` activity to ensure they match.

### **4. Data Flow with Source-Target Join**
You can use an **ADF Mapping Data Flow** to compare the data directly from the source and target using a join operation. This can help you identify records that exist in the source but not in the target, and vice versa.

#### Steps:
1. **Create a Data Flow**:
   - Add both the source and target datasets as inputs.
   - Use a `Join` transformation to match the records based on a primary key or unique identifier.
2. **Filter Mismatches**: Use a `Conditional Split` transformation to separate records that exist only in the source, only in the target, or in both.
3. **Report Differences**: You can either log the differences to a table, output them to a file, or send an alert if mismatches are found.

#### Example:
- Use the **Join** transformation in the data flow:
   - Join source and target datasets on a key.
   - Use a **Conditional Split** to identify rows that exist in the source but not in the target, and vice versa.

### **5. Reconciliation Based on Incremental Loads**
If you're doing **incremental loads** (e.g., loading data for specific time periods), you can reconcile data based on the incremental loads.

#### Steps:
1. **Track the Incremental Load**: Use a **watermark** or a **timestamp column** to track the incremental load.
2. **Reconcile for the Time Period**: Compare the data in the source and the target for the given time period.
3. **Log Reconciliation Results**: Use the `Log` activity in ADF to store the reconciliation results in a table or file for further analysis.

### **6. Use ADF’s Built-in Monitoring Features**
You can also leverage ADF’s **monitoring and logging features** for data reconciliation:
- ADF provides detailed monitoring for each pipeline run, including the number of rows written to the target.
- You can automate the reconciliation by tracking the number of rows transferred in ADF monitoring logs and compare them to the source system's row count.

### **7. Automating Reconciliation with Azure Monitor and Alerts**
- After each ADF activity (copy, data flow, etc.), you can use **Azure Monitor** to create custom log queries that compare the expected vs. actual row counts or other metrics.
- Set up **alerts** via Logic Apps or **Azure Monitor Alerts** that notify you when there’s a data discrepancy or when a pipeline fails the reconciliation process.

### **Summary of Approaches**:
- **Row Count Comparison**: Compare row counts between source and target using `Lookup` activities.
- **Column-Level Validation**: Validate data in specific columns between the source and target using SQL queries or data flows.
- **Hash/Checksum Comparison**: Use hash or checksum values to compare data integrity.
- **Source-Target Join**: Use ADF Mapping Data Flow to join and compare data directly between the source and target.
- **Incremental Load Reconciliation**: Compare data based on incremental load tracking.
- **Built-in Monitoring and Alerts**: Leverage ADF monitoring and Azure Monitor to automate reconciliation alerts.

These methods provide flexibility depending on your reconciliation requirements in ADF.




## Use ADF System Variables & Activity Outputs (for same pipeline reconciliation)

### 🛠️ **Steps to Implement**

### 1. **Add a Copy Activity**
- Name it `CopyData`
- Configure source and sink

### 2. **Add Pipeline Variables**
- `sourceCount` (Integer)
- `targetCount` (Integer)

### 3. **Set Variables**
- `SetSourceCount`:  
  ```@activity('CopyData').output.rowsRead```
- `SetTargetCount`:  
  ```@activity('CopyData').output.rowsCopied```

### 4. **Add If Condition**
Expression:
```@equals(variables('sourceCount'), variables('targetCount'))```

**True branch**:
- Proceed or log success (e.g., via Stored Proc)

**False branch**:
- Log failure
- Optional: Add **Fail activity** or alert via Logic App

---

## 💡 Optional: Logging
Store results in a SQL table or log file with:
- RunId: `@pipeline().RunId`
- Source/Target rows
- Status
- Timestamp: `@utcnow()`

---


-----------------
-----------------
-----------------

In ADF, logging during Copy Activity means capturing key runtime data like row counts, pipeline name, status, etc., and writing it to a target (SQL table, file, Log Analytics, etc.) for auditing or reconciliation.


---

✅ What You Can Log:

Source/target row counts

Copy duration

Pipeline/activity name

Status (success/failure)

Timestamps

Source/target table names



---

✅ How to Implement Logging in ADF (Basic Method):

🔸 Option 1: Log to SQL Table

1. Create a SQL table (e.g., CopyLog):

```
CREATE TABLE CopyLog (
    PipelineName NVARCHAR(100),
    ActivityName NVARCHAR(100),
    SourceRowCount INT,
    TargetRowCount INT,
    Status NVARCHAR(20),
    LogTime DATETIME DEFAULT GETDATE()
);

```

2. In ADF pipeline:

Use Copy Activity

Capture @activity('CopyData').output.rowsRead and rowsCopied

Use Stored Procedure Activity or another Copy Activity to insert this into CopyLog table



3. Use pipeline/system variables like:

@pipeline().Pipeline

@activity('CopyData').status

@utcNow() for timestamp





---

🔸 Option 2: Log to Log Analytics

1. Enable Diagnostic Logs in ADF


2. Route them to Log Analytics


3. Use Kusto queries to view ADF run logs:

```
ADFActivityRun
| where PipelineName_s == "MyPipeline"
| project ActivityName_s, Status_s, RowsRead_d, RowsWritten_d, Output

```


---

Let me know which target (SQL, file, or Log Analytics) you prefer and I’ll give you exact steps/code.

