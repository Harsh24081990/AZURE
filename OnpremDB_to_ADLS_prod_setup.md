**Steps to fetch huge on-prem SQL Server table → Azure ADLS (Prod)**

**1. Connectivity setup**

* Ensure **Self-hosted Integration Runtime (SHIR)** in Azure Data Factory (ADF) or Synapse to connect to on-prem SQL Server.
* Whitelist required outbound IPs from SHIR to Azure Storage endpoints.

**2. Source configuration**

* Use **ADF Copy Activity** (or Dataflow if transformation needed) with SQL Server as source.
* For huge data, use **partitioned copy** (via `query` with range predicates or ADF's built-in parallelism).
* Enable **batch size tuning** and **staged copy** if needed.

**3. Sink configuration (ADLS)**

* Choose **ADLS Gen2** as sink in Copy Activity.
* Use efficient formats for large data (e.g., Parquet or Delta instead of CSV).
* Set write behavior (`overwrite`, `append`).

**4. Performance optimization**

* Parallel copy from multiple partitions.
* Use compression (e.g., Snappy) for faster writes.

**Authentication management**

**SQL Server side:**

* In prod, connect via **SQL Authentication** (username/password stored in Azure Key Vault) or **Windows Authentication** if SHIR is domain joined.

**ADLS side:**

* **Recommended in production** → **Managed Identity (MI)** of ADF/Synapse linked service.

  * Assign **Storage Blob Data Contributor** role to the MI in ADLS account IAM.
  * No secrets stored — fully secure and rotated automatically.

**Why Managed Identity for ADLS?**

* No key rotation burden.
* No secret storage in configs.
* RBAC-based fine-grained access.

So for prod:

* **On-prem SQL** → SHIR with SQL Auth + credentials in Key Vault.
* **ADLS** → ADF Managed Identity authentication.
