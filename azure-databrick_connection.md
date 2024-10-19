# How to connect databricks notebook with ADF

- Create a linked service in ADF - `Azure Databricks delta lake`

![image](https://github.com/user-attachments/assets/f934b3b8-3bae-45b1-b7b4-a99e04f7a0ea)

- select authenticaion method as : Access token
  - other auth options available are :
    
    ![image](https://github.com/user-attachments/assets/3d3d3a82-b942-4f12-8c58-c89070507744)

- Select the databricks workspace
- Provide the access token generated in databricks.
- Select the Cluster ID
![image](https://github.com/user-attachments/assets/7d509139-4060-4b5e-8644-29fd15659273)

### How to generate access token in databricks:-

- Databricks --> User Settings --> `Generate New Tokan`: Copy and keep this token to be used in ADF.

### Run databricks notebook from ADF. 
- Now once the LS is created, to run the databricks notebook, simply create a pipeline.
- select the activity called "Notebook".
- use the linked service we have created and select the path of the notebook to use that. 
- we can also add trigger to run this pipeline at desired time. 

![image](https://github.com/user-attachments/assets/a58ddf2a-64e5-4eaa-bdc6-8d8c2159530f)  

---------------------------------------------------------------------------------------------

# How to connect databrick with Azure Storage Containers (ADLS/Blob). 
For connecting databricks with ADLS we need to create `Mount Point`. This mounting can be done using following 3 options:-
- Mounting through SAS Authentication
- Mounting through App Registration![image](https://github.com/user-attachments/assets/0cea2547-9c57-407e-8483-3acd5088e0d8)


