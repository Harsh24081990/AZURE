### Home page
<img width="941" alt="image" src="https://github.com/user-attachments/assets/f87765f5-8524-4c74-839a-bba2f2d7a1b5">

### Author tab
<img width="945" alt="image" src="https://github.com/user-attachments/assets/4988dbbd-b118-4456-9bb4-907d7f80a0f6">

### Monitor tab
<img width="793" alt="image" src="https://github.com/user-attachments/assets/3081fd09-1965-4104-ae4e-0786c6608eea">

### Manage tab
![image](https://github.com/user-attachments/assets/3b12d486-e266-4b7e-999e-3c1a963c08d8)
----------------------------------------------------------------------------

# Copy activity 
## General tab
<img width="410" alt="image" src="https://github.com/user-attachments/assets/681b5f13-6b18-45f6-a219-315301f66068"> 
---------------------------------------------------------

## Source tab
<img width="418" alt="image" src="https://github.com/user-attachments/assets/925cacd1-3528-433b-af6f-2b1dc2354cda"> 
---------------------------------------------------------

## Sink tab
![image](https://github.com/user-attachments/assets/98c8aeab-d1bc-4448-9b8c-3122cbfc508f)

- **Bulk insert table lock:** Use this to improve copy performance during bulk insert operation on table with no index from multiple clients.
- **Pre-copy script:** Specify a script for Copy Activity to execute before writing data into sink table in each run. You can use this property to clean up the pre-loaded data.
- **Disable perfromance metrics analysis:** This is to collect metrics such as DTU, DWU, RU, etc. for copy performance optimization and recommendations. If you are concerned with this behavior, please turn off this feature. 
---------------------------------------------------------- 
 
## mapping tab 
Truncate load option is available here.  
![image](https://github.com/user-attachments/assets/58eae4d0-0119-45fb-9c08-fc0b9131ec0b) 

---------------------------------------------------------------------
## Settings tab
![image](https://github.com/user-attachments/assets/392f1bc0-9491-4713-b6ee-9bbabcd60e44)

- **Maximum DIU:** Specify the maximum value of DIU to be used. Value can be 4-256. When you choose "Auto", the optimal DIU setting is dynamically applied based on your source-sink pair and data pattern.
  
- **Data consistency verification:** When selecting this option, copy activity will do additional data consistency verification between source and destination store after data movement. The verification includes file size check and checksum verification for binary files, and row count verification for tabular data.
  
- **Fault tolerance:** When selecting this option, you can ignore some errors occurred in the middle of copy process. E.g. incompatible rows between source and destination store, file being deleted during data movement etc.
    - **Fault Tolerance options:-**
    ![image](https://github.com/user-attachments/assets/36fa4278-bcc1-4b57-82df-9712404bc337)
    ![image](https://github.com/user-attachments/assets/2c8498a9-36b5-4479-9619-2dc39c0940ea)


- **Enable Logging:** When selecting this option, you can log copied files, skipped files and rows.
      - **Logging level:** `warning` and `info` : Info level will log all the copied files, skipped files and skipped rows. Warning level will log skipped files and skipped rows only.
      - following information will be captured in the log files generated at the location given in `Floder path`
         - Timestamp,Level,OperationName,OperationItem,Message
  - Example of log file whowing 'rejected rows' with `warning` level
```
Timestamp,Level,OperationName,OperationItem,Message
2024-10-08 21:33:29.3040524,Warning,TabularRowSkip,"""xx"",""Employee_10"",""27"",""67152.33"",""Address_10"",","Exception occurred when converting value 'xx' for column name 'id' from type 'String' (precision:, scale:) to type 'Int32' (precision:10, scale:255). Additional info: Input string was not in a correct format."
2024-10-08 21:33:29.3040524,Warning,TabularRowSkip,"""yy"",""Employee_11"",""36"",""51230.77"",""Address_11"",","Exception occurred when converting value 'yy' for column name 'id' from type 'String' (precision:, scale:) to type 'Int32' (precision:10, scale:255). Additional info: Input string was not in a correct format."
2024-10-08 21:33:29.7259287,Warning,TabularRowSkip,",,,,,","Cannot insert the value NULL into column 'id', table 'harsh_azure_sql_db.dbo.Employee'; column does not allow nulls. INSERT fails.
The statement has been terminated."
```
      
- **Enable stagging:** Specify whether to copy data via an interim staging store. Enable staging only for beneficial scenarios, e.g. load data into Azure Synapse Analytics via PolyBase, load data to/from Snowflake, load data from Amazon Redshift via UNLOAD or from HDFS via DistCp, etc.
----------------------------------------------------------

## User Properties

-----------------------------------------------------------

# Linked Services
### while creating a LS there are 2 options available for 'selecting accounts'
- From azure subscription
- Enter manually
<img width="425" alt="image" src="https://github.com/user-attachments/assets/97ea5a3a-9ce3-4b89-87c2-77504d927d4e">

- Azure subscription: You can select a storage account from the list of available accounts in your Azure subscriptions, in which case you don’t need to enter account name and account key in free form text fields.

- While choosing 'enter manually' we need to provide the 'URI' of the storage account and 'storage account key' manually. 
<img width="376" alt="image" src="https://github.com/user-attachments/assets/792a23bc-5c25-4495-939d-77d91b4c52f3"> 

----------------------------------------------------------------------



