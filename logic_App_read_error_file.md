QUE : how to check content of the error.csv using logic apps ?

**check the content of `error.csv` using Azure Logic Apps**, you can follow a straightforward flow. Here's a detailed guide to **read, check, and evaluate the contents of a CSV file stored in ADLS**:

---

### ✅ Scenario:  
You have an `error.csv` stored in **Azure Data Lake Storage (ADLS)** and you want **Logic Apps** to read the file and determine **if it contains any failed rows** (i.e., if it has data beyond the header).

---

### 🔧 Prerequisites:
- Logic App has access to **Azure Blob Storage** (used for ADLS Gen2)
- Your file is accessible by a **Storage account connection (via key, SAS, or managed identity)**

---

### 🔍 Steps to Check Content of `error.csv` in Logic App:

---

### 🔹 Step 1: Trigger Logic App
Use a trigger:
- `Recurrence` (e.g., every X minutes)
- Or `When HTTP request is received` (if called by ADF pipeline)

---

### 🔹 Step 2: Get File Content from ADLS
1. Add action: **Azure Blob Storage → Get blob content**
2. Configure:
   - **Storage account** connection
   - **Container**: e.g., `adls-errors`
   - **Blob path**: `rejected/error.csv`

---

### 🔹 Step 3: Check if the File Has Data

Now we want to check whether `error.csv` contains rows (not just header).

---

### ✅ Option 1: **Simple Length Check**  
**Action:** *Add a Condition*  
In the condition field, use the following expression:
```expression
@greater(length(body('Get_blob_content')), 30)
```

💡 Explanation:
- This checks if the file size/content length is > 30 characters (adjust as needed for your header size).

---

### ✅ Option 2: **Split by Lines and Count Rows** (Better)
To parse the CSV content and check if rows exist:

1. **Add "Compose" action**:
   - Input:  
     ```expression
     split(string(body('Get_blob_content')), '\n')
     ```

2. **Add Condition** to check row count:
   ```expression
   @greater(length(outputs('Compose')), 1)
   ```
   - This ensures more than **1 line** (1 = header only; >1 = failed rows present)

---

### 🔹 Step 4: If True → Send Email
In the True branch of the condition:
- Add **Outlook 365 → Send an email (V2)** or use any other email connector.
- Include the error file name or sample rows in body.

---

### 🧼 Optional: Post-processing
- Move the file to `processed/` folder
- Or delete it to avoid repeat processing (use `Delete blob`)

---

### 🔁 Flow Summary:
```
[Trigger] → [Get Blob Content] → [Split by '\n'] → [Check row count > 1] → [Send Email]
```

---

Want me to give you a sample Logic App JSON definition for this?
