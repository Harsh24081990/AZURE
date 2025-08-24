##### Q: there are multiple folders in a ADLS containers. having multiple files in each folders. How to create ADF pipeline for copying all the folders files based on some conditions. For example if conditon1 is satisfied then only copy the file from folder1, if condition 2 is satisfied then only copy from folder2 etc.. Write the steps /activities to achieve this using a single ADF pipeline.

✅ you can centralize all folder conditions in a **file or table**, then use a **Lookup** + **ForEach** + **If Condition** pattern in ADF. Here's how:
Below is the step-by-step process, including exact placement of each activity in the pipeline canvas:

---

### 🔧 STEP 1: Create the SQL Table with Conditions

Run this SQL in your Azure SQL Database:

```sql
CREATE TABLE folder_conditions (
  folderName VARCHAR(100),
  shouldCopy VARCHAR(10)  -- 'true' or 'false'
);
```

Insert sample data:

```sql
INSERT INTO folder_conditions VALUES ('folder1', 'true'), ('folder2', 'false'), ('folder3', 'true');
```

---

### 🔧 STEP 2: Create the Source Dataset (Azure SQL)

1. Go to **Manage > Datasets > New Dataset**
2. Choose **Azure SQL Database**
3. Name it `ds_folderConditions`
4. In the pipeline, this will be used in the **Lookup activity**

---

### 🔧 STEP 3: Add Lookup Activity (on pipeline canvas)

1. On the **main pipeline canvas**, drag **Lookup activity**
2. Name it: `LookupFolders`
3. Settings tab:

   * Source dataset: `ds_folderConditions`
   * Query: `SELECT folderName, shouldCopy FROM folder_conditions`
   * First row only: **false**

📍 **Placement**: Directly on the **main canvas** (not inside any other activity)

---

### 🔧 STEP 4: Add ForEach Activity (on pipeline canvas)

1. Drag **ForEach activity** onto the **main canvas**
2. Name it: `ForEachFolder`
3. Settings tab:

   * Items: `@activity('LookupFolders').output.value`
   * Batch count: 1 (sequential) or higher (for parallel)

📍 **Placement**: On the **main canvas**, and connect it **after `LookupFolders`**

---

### 🔧 STEP 5: Inside ForEach → Add If Condition

1. Open the **ForEach activity**
2. Inside its activity box, drag an **If Condition**
3. Name it: `CheckShouldCopy`
4. Settings → Expression:

   ```expression
   @equals(item().shouldCopy, 'true')
   ```

📍 **Placement**: Inside `ForEachFolder` activity

---

### 🔧 STEP 6: Inside If Condition → True Branch → Add Copy Activity

1. Open **True** branch of `CheckShouldCopy`
2. Drag **Copy Data activity**
3. Name it: `CopyFolderFiles`
4. Source tab:

   * Use a **parameterized dataset** for folder path (explained below)
   * Set folder path to:

     ```expression
     @concat('adls/container/', item().folderName, '/')
     ```
5. Sink tab:

   * Define your destination (another ADLS, blob, SQL table, etc.)

📍 **Placement**: Inside the **True branch** of the `If Condition` activity

---

### 🔧 STEP 7: Create a Parameterized Dataset for Source

1. Go to **Manage > Datasets > New Dataset**
2. Choose **Azure Data Lake Storage Gen2 → JSON/DelimitedText**
3. Name it: `ds_sourceFolder`
4. On the Parameters tab, add:

   * Name: `folderName` (string)
5. In **Connection → File path**, replace static folder with:

   ```expression
   @dataset().folderName
   ```

📍 Use this dataset in the **Copy Activity Source**

---

### ✅ Summary of Activity Structure

```
Pipeline Canvas:
  ├── LookupFolders (Lookup Activity)
  └── ForEachFolder (ForEach)
         └── CheckShouldCopy (If Condition inside ForEach)
               └── True → CopyFolderFiles (Copy Data Activity)
```

Let me know if you want to add logging or handle errors.
