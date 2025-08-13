### Note : Mounting is optional. Connection is mandatory. Once connection is setup, using abfss:// path directly is more secure.
------

# How to connect databrick with Azure Storage Containers (ADLS/Blob) ?

For connecting databricks with ADLS we need to create `Mount Point`. This mounting can be done using following 3 options:-
- Mounting through SAS Authentication
- Mounting through App Registration
- Mounting through Secret Scope" -- Best Practice

# *********************************************

# Mounting through SAS authentication. (without using key vault's secret scope)

- Generate SAS tokens.
	- Go to ADLS account
   	- under `Security + Networking` select `Shared access signature`
   	- Fill the required details and click on **'Generate SAS and connection string'**

  ![image](https://github.com/user-attachments/assets/f59581a7-5341-40aa-9fc7-97f0c18455a6)

- Make note of:
  - Storage account name
  - Container_name
  - SAS token
  - Any mount point name
- Give the above details in the databricks `dbutils.fs.mount` cammand.

```python
# Azure Container name
# Azure Stoage account name
# Azure Storage account SAS token
# Databricks Mount point name (it could be anything /mnt/.....)

#code template
dbutils.fs.mount( source = 'wasbs://<conatiner-name>@<storage-account-name>.blob.core.windows.net', 
                 mount_point= '<mount-point-name>', extra_configs ={'fs.azure.sas.<conatiner-name>.<storage-account-name>.blob.core.windows.net':'<SAS-Token>'})
```
- Now we can use this mount point to access (read/write/modify) all the objects present in the ADLS container. 

# *********************************************

# Mounting through App Registration. (without using key vault's secret scope)
###### App registration makes use of `MS Entra ID` (Earlier known as Active Directory). so rather than providing SAS token to the databricks, we register the app (databricks) in Entra ID and create a username and password for the app being registered. 

- Go to Azure --> **`Microsoft Entra ID`**
- Click **`App registration`** from left panel.
- Click on `+ New registration`
- Give some`Name` to the application we want to register (ex. databricks) --> Click on Register. 
- Note down the following from the app we just now registered:-
	- `Display name`
	- `Application (client) ID`
	- `Directory (tenant) ID`
  
###### Now since we have the user id (client ID) ready, we also need to create password for the same.

- Open the app we registered --> Go to **`Certificates & secrets`** (In the left panel of the application)
- Click on **`Client secrets`** --> `+New client secret`
- Give some description and click `Add'
- It would generate a password (secret) with some 'Value' and 'Secret ID'. Make a note of **`Value`** of this secret. 

###### Now, using Entra ID we have registered the application with username (Client ID) and password (Secret), The next thing is to provide desired access to this application. For doing that follow below steps:-

- Goto Home --> `ADLS account`
- Goto **`Access Control (IAM)`** (available in the left panel of the ADLS account)
- Click on --> `+ Add` --> **`Add role assignment`**
- In the Add role assignment window, search for **`Storage Blob Data Contributor`** (This role allows read, write and delete access to Azure Storage blob containers and data)
- Click 'Next', `Choose Assign access to` : `User, group or service principal`
- Search for the application name we had registered. 
- Click `Review plus assign`

###### ---------------------------------------
###### Now go to Databricks. Use the `dbutils.fs.mount` command with below details like :-
- container-name
- storage-account-name
- some mount point name 
- Extra configs:
	- **client.id**: "application-id" (of the registered app)
	- **client.secret**: "service-credential-key" (**value** of the secret we created)
	- **tennant-id** (mention this in the endpoint url in dbutil command)

```python
# Container name (azure container name)
# Stoage account name (azure storage account)
# Tennant Id (tenant id of the registered app)
# Application Id (app id of the registered app)
# Secret value (value of the secreate we created for the registered app)
# databricks Mount point name (it could be anything /mnt/.....)

#Code Template 

configs = {"fs.azure.account.auth.type": "OAuth",
       "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
       "fs.azure.account.oauth2.client.id": "<application-id>"",
       "fs.azure.account.oauth2.client.secret": "<service-credential-key>",
       "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<tennant-id>/oauth2/token",
       "fs.azure.createRemoteFileSystemDuringInitialization": "true"}

dbutils.fs.mount(source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net",mount_point = "<mount-point-name>",extra_configs = configs)
```
   
- Now we can test the mount point using below code:
```python
%fs
ls /mnt/somename
```

# *********************************************

# Mounting Using key valult's Secret Scope while doing mounting. - Best practice. 
Using the key vault make sure that no SAS tokens or app secrets are directly shared between systems, rather they use key valts to store the secrets and token and use them in encrypted manner so that no can see the the passwords. 

- create a new `Key Valult` or use the existing one.

	- Go to Key Vault
	- In the left Pannel, select `Secrets`
	- Click on 'Generate/Import' to **create a new secret.**
	- Give some `name` and `secrete value`
	- Create a secret

![image](https://github.com/user-attachments/assets/b7334473-206d-4e89-b191-afe0e82af47c)

### Make note of Key vault properties

![image](https://github.com/user-attachments/assets/9081536c-3069-48e7-937b-0e57a712bf26)

### Now create a `Secret Scope` in databricks. In Azure databricks URL, at the end type --> #secreats/createScope
- give some `Scope Name`
- give `DNS Name` (Vault URI from azure Key vault properties)
- give `Resource ID` (from azure Key vault properties)

![image](https://github.com/user-attachments/assets/9011f22b-a5b0-4d7f-ab8d-3fec09db6b22)

##### Now this Scope (created in databricks) can be used in notebook code to connect with azure storage (ADLS).
##### Use `scope` name and `key` in the `dbutils.fs.mount` code in databricks. 
- `Scope name` --> The one we created secret scope in the databricks.
- `Key` --> Name of the azure key vault's 'secrete name' under which we have saved our SAS token or app registration secret.

### Note : WHhile using the Azure key vault, everything remains same as using app registration without key vault, only chage is that instead of passing client.secret value directly, here we need to use `dbutils.secrets.get` method and provide databricks secret `scope name` and `key` (azure key vault secret name).
```python
# Azure Container name
# Azure Stoage account name
# Tennant Id (tenant id of the registered app)
# Application Id (app id of the registered app)
# databricks Mount point name (it could be anything /mnt/.....)
# Databricks secret scope name
# Azure key vault key name containing the secret info

#Code Template 

configs = {"fs.azure.account.auth.type": "OAuth",
       "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
       "fs.azure.account.oauth2.client.id": "<application-id>"",
       "fs.azure.account.oauth2.client.secret": dbutils.secrets.get(scope="<databricks-secret-scope-name>",key="<key-vault-secret-name>"),
       "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<tennant-id>/oauth2/token",
       "fs.azure.createRemoteFileSystemDuringInitialization": "true"}

dbutils.fs.mount(source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net",mount_point = "<mount-point-name>",extra_configs = configs)
```

## ======================================

So basically we encrypt SAS token or app registry secret value using "Key Vault".

[ databricks community account does not support Secret Scope. So we can create databricks account from Azure portal and there we can use secret scope]
The main purpose of secret scope is to hide the password of azure from databricks. 

-------------------------------------------------------------------------------------------------------------

`dbutils` --- is databricks function (not spark function)
	- `dbutils.fs.mounts()` ---> To list all the already created mount points. 
	- `dbutils.fs.help()` -->  Displays all the dbutils command. 
 
-------------------------------------------------------------------------------------------------------------


