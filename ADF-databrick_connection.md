### Note : In **Azure Data Factory (ADF) Notebook activity** for **Databricks**, when you create a **Databricks linked service**, the **Authentication method** dropdown usually has these options:

1. **Access token** – Use a Databricks personal access token.
2. **Azure Managed Identity (system assigned and user assigned)** – Uses the managed identity of ADF to authenticate to Databricks.
3. **Service Principal** – Authenticate via an Azure AD service principal.

**Which to select:**

* For **production**, **Managed Identity** is preferred (more secure, no secrets in ADF).
* **Access token** can be used for **testing/dev** or if Managed Identity isn’t set up.
* **Service Principal** is used in scenarios where Managed Identity is not possible, or you need more granular Azure AD control.

------------------------------------

# Steps to connect databricks notebook with ADF ?

- Create a linked service in ADF - `Azure Databricks delta lake`

![image](https://github.com/user-attachments/assets/f934b3b8-3bae-45b1-b7b4-a99e04f7a0ea)

- select authenticaion method as : Access token
  - other auth options available are :
    
    ![image](https://github.com/user-attachments/assets/3d3d3a82-b942-4f12-8c58-c89070507744)

- Select the databricks workspace
- Provide the access token (generated in databricks).
- Select the Cluster ID
![image](https://github.com/user-attachments/assets/7d509139-4060-4b5e-8644-29fd15659273)

### How to generate access token in databricks:-

- Databricks --> User Settings --> `Generate New Tokan`: Copy and keep this token to be used in ADF.

### Nowe we can Run databricks notebook from ADF. 
- Now once the LS is created, to run the databricks notebook, simply create a pipeline.
- select the activity called "Notebook".
- use the linked service we have created and select the path of the notebook to use that. 
- we can also add trigger to run this pipeline at desired time. 

![image](https://github.com/user-attachments/assets/a58ddf2a-64e5-4eaa-bdc6-8d8c2159530f)  

---------------------------------------------------------------------------------------------



