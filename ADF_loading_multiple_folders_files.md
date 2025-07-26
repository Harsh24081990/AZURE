##### Q: there are multiple folders in a ADLS containers. having multiple files in each folders. How to create ADF pipeline for copying all the folders files based on some conditions. For example if conditon1 is satisfied then only copy the file from folder1, if condition 2 is satisfied then only copy from folder2 etc.. Write the steps /activities to achieve this using a single ADF pipeline. <img width="1070" height="172" alt="image" src="https://github.com/user-attachments/assets/e2cb3511-5d04-4797-a282-9fa6500eed17" />

✅ you can centralize all folder conditions in a **file or table**, then use a **Lookup** + **ForEach** + **If Condition** pattern in ADF. Here's how:

---

### 🔧 **Steps to Achieve This**
#### **1. Store Conditions in a Table or File**
Example (in SQL table or CSV/JSON file):

| folderName | shouldCopy |
| ---------- | ---------- |
| folder1    | true       |
| folder2    | false      |
| folder3    | true       |

---
#### \*\*2. Add a **Lookup Activity**
* Source: point to the table/file
* Output: a list of folder-condition pairs
---
#### \*\*3. Add a **ForEach Activity**
* Items: `@activity('Lookup1').output.value`
* Batch count: adjust as needed (or leave default)
---
#### **4. Inside ForEach → Add If Condition**
* Expression: `@equals(item().shouldCopy, 'true')`
---
#### **5. Inside If Condition → Add Copy Activity**
* Source folder: `@concat('adls/container/', item().folderName, '/')`
* Sink: your target path
* Use parameterized datasets for flexibility.
---
### ✅ **Benefits**

* Dynamic control
* Easily managed through data
* Scales to any number of folders
---


