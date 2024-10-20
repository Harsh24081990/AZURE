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
- Give the above details in the databricks `dbutils.fs.mount` cammand.
- Give any mount point name while running the command.
- Now we can use this mount point to access (read/write/modify) all the objects present in the ADLS container. 

## ======================================

# Mounting through App Registration. (without using key vault's secret scope)

## ======================================

# Using key valult's Secret Scope while doing mounting. - Best practice. 
Using the key vault make sure that no SAS tokens or app secrets are directly shared between systems, rather they use key valts to store the secrets and token and use them in encrypted manner so that no can see the the passwords. 

- create a new `Key Valult` or use the existing one.

	- Go to Key Vault
	- In the left Pannel, select `Secrets`
	- Click on 'Generate/Import' to **create a new secret.**
	- Give some name and `secrete value` ex. `SAS token` or `APP Secrete`
	- Create a secret

![image](https://github.com/user-attachments/assets/b7334473-206d-4e89-b191-afe0e82af47c)

### Make note of Key vault properties

![image](https://github.com/user-attachments/assets/9081536c-3069-48e7-937b-0e57a712bf26)

### Now create a `Secret Scope` in databricks. In Azure databricks URL, at the end type --> #secreats/createScope
- give some `Scope Name`
- give `DNS Name` (from azure Key vault properties)
- give `Resource ID` (from azure Key vault properties)

![image](https://github.com/user-attachments/assets/9011f22b-a5b0-4d7f-ab8d-3fec09db6b22)

##### Now this Scope (created in databricks) can be used in notebook code to connect with azure storage (ADLS).
##### Use `scope` name and `key` in the `dbutils.fs.mount` code in databricks. 
- `Scope name` --> The one we created secret scope in the databricks.
- `Key` --> Name of the azure key vault's 'secrete' under which we have saved our SAS token or app registration secret.

## ======================================

So basically we encrypt SAS token or app registry secret value using "Key Vault".

[ databricks community account does not support Secret Scope. So we can create databricks account from Azure portal and there we can use secret scope]
The main purpose of secret scope is to hide the password of azure from databricks. 

-------------------------------------------------------------------------------------------------------------

`dbutils` --- is databricks function (not spark function)
	- `dbutils.fs.mounts()` ---> To list all the already created mount points. 
	- `dbutils.fs.help()` -->  Displays all the dbutils command. 
 
-------------------------------------------------------------------------------------------------------------


