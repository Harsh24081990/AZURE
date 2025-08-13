Here’s a **ready-to-use pattern** for an **ADF pipeline calling a Databricks notebook that reads/writes ADLS using Managed Identity (MI)**:

---

### **1. Assign Roles in Azure**

* Enable **System-Assigned Managed Identity** on ADF or Databricks cluster.
* Assign **Storage Blob Data Contributor** role on the ADLS/Blob container.

---

### **2. Databricks Notebook Code (Python / PySpark)**

```python
# Set Spark configs for Managed Identity
storage_account = "<your-storage-account>"
container_name = "<your-container>"

spark.conf.set(f"fs.azure.account.auth.type.{storage_account}.dfs.core.windows.net", "ManagedIdentity")

# Read a CSV file from ADLS
df = spark.read.csv(f"abfss://{container_name}@{storage_account}.dfs.core.windows.net/input/data.csv", header=True, inferSchema=True)

df.show(5)

# Write a Delta file back to ADLS
df.write.format("delta").mode("overwrite").save(f"abfss://{container_name}@{storage_account}.dfs.core.windows.net/output/delta_table")
```

---

### **3. ADF Pipeline Setup**

* **Activity Type:** Databricks Notebook.
* **Linked Service:** Azure Databricks → **Authentication:** Managed Identity (System-Assigned).
* **Notebook Path:** Point to the notebook above.
* **Parameters:** Pass any file paths or configs if needed.

---

### **4. Notes**

* No secrets or tokens stored in ADF.
* MI automatically handles token refresh.
* Works in production for secure, automated pipelines.

---

If you want, I can also give a **diagram showing ADF → Databricks → ADLS with MI flow**, which helps for interviews or documentation. Do you want me to create that?
