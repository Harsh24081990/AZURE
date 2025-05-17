#### Que : In ADF, there is a ADLS container and inside it multiple CSV files are presnet in INPUTDATA folder. each file have different sizes.. give the steps to create a pipeline to copy the only files which are less than 10 MB.

#### ANS : To copy **only CSV files smaller than 10 MB** from an **Azure Data Lake Storage (ADLS)** container using **Azure Data Factory (ADF)**, you need to combine **filtering logic with metadata retrieval**. Here’s a step-by-step guide:

---

## ✅ Goal

📁 `ADLS_CONTAINER/INPUTDATA/*.csv`
🔁 Copy only files **< 10 MB**
📤 To: Some sink (e.g., another ADLS folder, Blob, SQL, etc.)

---

## 🧭 Step-by-Step ADF Pipeline

### 🔹 Step 1: Create a New Pipeline

In ADF:

1. Go to **Author** → Click **+ (Add)** → **Pipeline**
2. Name your pipeline (e.g., `CopyFilesLessThan10MB`)

---

### 🔹 Step 2: Add a **Get Metadata** Activity

This fetches file list & sizes.

* **Name**: `GetFilesMetadata`
* **Dataset**: ADLS **dataset pointing to the folder** (`INPUTDATA`)
* **Field list**: Select `Child Items`

✅ This retrieves all file names in the folder.

---

### 🔹 Step 3: Add a **ForEach** Activity

Iterates over files.

* **Items**: `@activity('GetFilesMetadata').output.childItems`
* **Type**: `ForEach`
* Check `Sequential` if your files are small and don’t need parallelism.

---

### 🔹 Step 4: Inside ForEach → Add a **Get Metadata (per file)**

To get size of each file:

* **Name**: `GetFileSize`
* **Dataset**: Use same ADLS dataset, but **parameterized with file name**

  * e.g., parameter: `@item().name`
* **Field list**: Select `Size`

---

### 🔹 Step 5: Add an **If Condition** Activity (still inside ForEach)

Check if file size < 10 MB:

* **Expression**:

```expression
@less(activity('GetFileSize').output.size, 10485760)
```

(`10 MB = 10 * 1024 * 1024 = 10,485,760 bytes`)

---

### 🔹 Step 6: Inside If Condition → Add a **Copy Data** Activity

Only triggered if file is small enough.

* **Source dataset**: Parameterized ADLS dataset (use file name)
* **Sink dataset**: Your destination (e.g., another ADLS container/folder)

---


## 🎯 Summary Workflow

```
Get Metadata (folder) 
   ↓
ForEach (each file)
   ↓
   Get Metadata (file size)
   ↓
   If Condition (size < 10MB)
      ↓
      Copy Data (that file)
```
Yes, you still need the first Get Metadata activity before the ForEach.
Why? Because that’s how you get the list of files to iterate over.
| Step                    | Why It's Needed                                 |
| ----------------------- | ----------------------------------------------- |
| `Get Metadata` (folder) | Lists all files so `ForEach` can loop over them |
| `ForEach`               | Iterates over file names                        |
| `Get Metadata` (file)   | Gets size of one file at a time                 |

---

