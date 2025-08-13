You can connect **Databricks** with **Azure Storage** (ADLS Gen2 or Blob) mainly in these ways:

---

### **1. Using Account Key**

```python
spark.conf.set("fs.azure.account.key.<storage-account-name>.dfs.core.windows.net","<account-key>")

df = spark.read.csv("abfss://<container>@<storage-account>.dfs.core.windows.net/<file-path>")
```

**Pros:** Simple.
**Cons:** Not secure for production; keys can expire.

---

### **2. Using Shared Access Signature (SAS)**

```python
spark.conf.set("fs.azure.sas.<container>.<storage-account>.blob.core.windows.net","<sas-token>")

df = spark.read.csv("wasbs://<container>@<storage-account>.blob.core.windows.net/<file-path>")
```

**Pros:** Token-based, safer than account key.
**Cons:** SAS token has expiry; needs rotation.

---

### **3. Using Service Principal (Recommended for Prod)**

1. **Create Azure AD App (SP)** → Assign Storage Blob Data Contributor role to container/storage.
2. **Configure Databricks**:

```python
spark.conf.set("fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net", "OAuth")
spark.conf.set("fs.azure.account.oauth.provider.type.<storage-account>.dfs.core.windows.net",
               "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider")
spark.conf.set("fs.azure.account.oauth2.client.id.<storage-account>.dfs.core.windows.net", "<client-id>")
spark.conf.set("fs.azure.account.oauth2.client.secret.<storage-account>.dfs.core.windows.net", "<client-secret>")
spark.conf.set("fs.azure.account.oauth2.client.endpoint.<storage-account>.dfs.core.windows.net", "https://login.microsoftonline.com/<tenant-id>/oauth2/token")
```

---

### **4. Using Managed Identity (Recommended for ADF/Prod)**

* Enable **Managed Identity** for Databricks or ADF.
* Assign **Storage Blob Data Contributor** role.
* Access storage without storing secrets:

```python
spark.conf.set("fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net", "ManagedIdentity")

df = spark.read.csv("abfss://<container>@<storage-account>.dfs.core.windows.net/<file-path>")
```

---

### **5. Mount Storage (Optional)**

You can mount ADLS/Blob to `/mnt/<name>` for easier path handling:

```python
dbutils.fs.mount(
  source = "abfss://<container>@<storage-account>.dfs.core.windows.net/",
  mount_point = "/mnt/<mount-name>",
  extra_configs = {"fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net":"ManagedIdentity"}
)
```

**Note:** Mounting is optional; using `abfss://` path directly is more secure.

---

I can make a **small reference table for all connection types with pros/cons and production recommendation** for you if you want. Do you want me to do that?
