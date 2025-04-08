Yes, **Azure Databricks** (ADB) can connect to **Azure Data Lake Storage (ADLS)** using **mount points**, but as you've correctly mentioned, issues arise when ADLS is configured to **block public endpoints** (i.e., when it's restricted to private endpoint access only), which can prevent Databricks from accessing the storage over the public internet.

In such cases, you need to make sure that Databricks is able to access ADLS securely through **private endpoints** or **VNet (Virtual Network) integration**. Let me walk you through how to set this up and resolve the issue:

### **Challenges with Public Endpoints Blocked**

When **Azure Data Lake Storage (ADLS)** is restricted to **private endpoints** (i.e., it's only accessible through **private IP addresses** within a specific Virtual Network), trying to connect from **Azure Databricks** over the public endpoint will fail, because Databricks tries to access ADLS over the public internet.

### **Steps to Resolve This Issue**

1. **Set Up Private Link for ADLS**
   - **Azure Private Link** allows you to access **Azure resources** like **ADLS** securely over a private endpoint within a virtual network (VNet), bypassing public internet access.
   - You'll need to create a **private endpoint** for **ADLS** and integrate it into your VNet. This ensures that Databricks can access ADLS securely.

#### a. **Create a Private Endpoint for ADLS**

1. In the **Azure Portal**, navigate to your **Azure Data Lake Storage (ADLS)** account.
2. Under the **Networking** section, select **Private Endpoint Connections**.
3. Click on **+ Private Endpoint** to create a new private endpoint.
4. During the private endpoint creation:
   - Select the **VNet** that **Databricks** will use to access ADLS (ensure Databricks is within the same VNet or peered VNet).
   - Choose the **subnet** within the VNet.
   - Associate the private endpoint with your **ADLS** resource.
5. Once created, the **private endpoint** will have a **private IP address** within the VNet.

#### b. **Update Databricks Cluster to Use VNet Integration**

1. Go to your **Databricks Workspace** in the **Azure Portal**.
2. Configure the **Databricks cluster** to connect to the VNet. You need to ensure the cluster can access the **private endpoint** you created for ADLS.
   - In the Databricks workspace, navigate to **Clusters**.
   - When creating or configuring a cluster, select **VNet Injection** (this is Databricks’ VNet integration feature) and choose the **VNet** where the ADLS private endpoint resides.
   
#### c. **Mount ADLS Using Databricks Mount Point**

Once the private endpoint is set up, you can **mount** the **Azure Data Lake Storage** using Databricks' **DBFS (Databricks File System)**, just like you would if ADLS were accessible through public endpoints, but now the traffic will go through the private IP.

Here is an example of how to mount **ADLS Gen2** to **Azure Databricks** using **DBFS**:

```python
# Define the configuration for the mount point
configs = {
    "spark.databricks.secret.scope": "your_scope",
    "spark.databricks.secret.key": "your_key",
    "spark.hadoop.fs.azure": "org.apache.hadoop.fs.azure.NativeAzureFileSystem",
    "spark.hadoop.fs.azure.account.key.your_adls_account_name.blob.core.windows.net": "your_account_key"
}

# Mount the ADLS Gen2 to DBFS
dbutils.fs.mount(
    source = "abfss://your-container-name@your-adls-account-name.dfs.core.windows.net/",
    mount_point = "/mnt/your_mount_point",
    extra_configs = configs
)
```

Make sure to replace `"your-adls-account-name"`, `"your-container-name"`, and `"your_mount_point"` with actual values.

### **Additional Considerations**

1. **DNS Resolution for Private Endpoint**:
   - Make sure that the **DNS resolution** for the private endpoint is properly set up. The DNS settings should resolve the ADLS endpoint to the **private IP address** within the VNet.
   - You can configure **Azure DNS Private Zones** to manage DNS resolution within your VNet.

2. **VNet Peering (if necessary)**:
   - If your **Databricks workspace** and **ADLS private endpoint** are in different VNets, you’ll need to set up **VNet Peering** between those VNets to ensure that the traffic can flow between them.

3. **Security and Permissions**:
   - Ensure that the **Databricks cluster** has the necessary permissions to access the private endpoint. This typically involves granting the required **Azure RBAC** permissions (such as **Storage Blob Data Reader**) to the **Databricks Managed Identity** or **Service Principal**.
   
4. **Firewalls and Virtual Networks**:
   - Ensure that the **ADLS** firewall settings allow traffic from the Databricks subnet or VNet.
   - If ADLS has a **firewall rule** restricting access to specific networks, ensure that the VNet where Databricks is running is allowed.

### **Summary of Steps**
```
1. **Create a private endpoint for ADLS** and associate it with a **VNet**.
2. **Configure Azure Databricks** to use **VNet Injection** for VNet access.
3. **Mount ADLS to Databricks** using a private IP address through the VNet.
4. **Ensure DNS resolution** is set up correctly for private endpoints.
5. **Ensure appropriate permissions** and firewall settings for secure access.
```
By implementing **Private Link** and **VNet integration**, you can securely connect **Azure Databricks** to **Azure Data Lake Storage (ADLS)**, even when ADLS is restricted to **private endpoints** only.
