## Que: how to know what rows were rejected while using a copy activity in ADF ?

When using the **Copy Activity** in Azure Data Factory (ADF), rows can be rejected during the copy process due to various reasons such as **schema mismatches, data conversion errors, or integrity constraints.** To identify the rejected rows and diagnose issues, you can use **fault tolerance** settings and **logging** mechanisms built into the Copy Activity.

Here's a step-by-step guide on how to check the rejected rows while using Copy Activity in ADF:

### 1. **Enable Fault Tolerance in Copy Activity**
Azure Data Factory allows you to **capture rejected rows** through fault tolerance settings in the Copy Activity. This ensures that rows that fail to copy due to errors are redirected to a different location for review.

#### Steps to Configure Fault Tolerance:
1. In the ADF **Copy Activity**, go to the **Settings** tab.
2. In the **Fault tolerance** section:
   - Enable **"Skip incompatible rows"**: This option allows the Copy Activity to continue processing valid rows while skipping and logging the incompatible ones.
   - **Log errors**: Set up error logging to capture the details of the rejected rows.
   - Choose **"Redirect row"**: Redirect the rows that failed during the copy process to a different output destination (such as a Blob Storage, SQL table, or Data Lake).
   
   Example fault tolerance settings:
   ```text
   Fault tolerance:
   - Skip incompatible rows: True
   - Error logging: Redirect row
   - Logging destination: Blob Storage (or any other supported sink)
   ```

3. In the **Error settings**, specify a **sink** where the rejected rows will be stored. This sink could be:
   - **Azure Blob Storage** (e.g., as CSV/JSON files).
   - **SQL Database** (insert the rejected rows into a separate error table).
   - **Data Lake** (store the rejected rows in a structured format for further analysis).

### 2. **Configure Logging for Rejected Rows**
Once you configure the error handling settings, ADF will automatically log the rejected rows to the specified location. For example:
- If you set the sink to Blob Storage, the rejected rows will be stored in a file (e.g., CSV or JSON) in a designated container.
- You can review the file to analyze the reason for rejection.

### Example: Redirect Rejected Rows to Blob Storage
```json
{
  "type": "CopyActivity",
  "typeProperties": {
    "source": {
      "type": "AzureSqlSource"
    },
    "sink": {
      "type": "BlobSink",
      "writeBatchSize": 10000
    },
    "faultTolerant": {
      "skipIncompatibleRows": true,
      "logErrorRows": true,
      "errorFilePath": "adls://rejected-rows/error-log.csv"
    }
  }
}
```

### 3. **Check the Error Log**
Once the pipeline runs, you can check the log file or the database table where rejected rows are stored. The log will typically contain:
- The **rejected row** data.
- The **error code** and **error message** that describes why the row was rejected (e.g., type conversion issue, null constraint violation).

For example, if you redirect errors to Blob Storage, you can open the error file to view details like:
```csv
RowData,ErrorCode,ErrorMessage
"123, 'Invalid Data'",TypeMismatch,Could not convert value to the expected type
```

### 4. **Send Notifications for Rejected Rows**
Once you capture the rejected rows, you can set up a notification system to alert you about errors during the Copy Activity. Here’s how to do it:

#### Use Azure Logic Apps for Notifications:
- After the Copy Activity completes, you can trigger an **Azure Logic App** to send an email notification if there are rejected rows in the log file.
- The Logic App can read the error log file from Blob Storage (or any other destination) and include the details of the rejected rows in an email notification.

#### Steps:
1. Add a **Web Activity** or **Azure Function Activity** at the end of your ADF pipeline to trigger the Logic App.
2. In the Logic App, set up an action to check the error file and send an email notification if rejected rows are found.

### 5. **Use ADF Pipeline Logs**
ADF also provides pipeline-level logging. You can:
- **Monitor the pipeline** to check if any Copy Activity failed.
- Review the **Activity run logs** to identify issues related to the Copy Activity.
- If error logging is enabled, ADF will show a summary of the rows rejected during the execution of the Copy Activity.

### Summary of Steps to Identify Rejected Rows in Copy Activity:
1. **Enable fault tolerance**: Configure the Copy Activity to skip incompatible rows and redirect rejected rows to a separate sink.
2. **Configure error logging**: Log rejected rows to a storage location such as Azure Blob Storage, SQL table, or Data Lake.
3. **Check error logs**: Review the log file or table containing the rejected rows to understand why they were rejected.
4. **Send notifications**: Set up a notification system (e.g., Azure Logic Apps or Functions) to send an email alert about the rejected rows.

By configuring **fault tolerance and error logging**, you can effectively capture and review rejected rows in ADF’s **Copy Activity**.

------------------------------------------------------------------------------------

## Que: how to check the rejected rows while running a ADF Data Flow pipeline ? how to send the notification mentioning the rows which got rejected ?
To **check rejected rows** while running an Azure Data Factory (ADF) pipeline and send notifications about the rejected rows, you can implement a few key mechanisms. Rejected rows usually occur due to **data validation failures, transformation errors, or mismatches** during operations like copying data or mapping in a **Data Flow**.

Here’s a guide on how to handle rejected rows and send notifications:

### 1. **Capture Rejected Rows in Data Flow**
If you are using **Mapping Data Flow** in ADF, you can capture rejected rows by configuring the **Error Row Handling** mechanism:

- In the **Data Flow**, select the transformation (e.g., **Sink** or **Transformation**) where you want to handle errors.
- Set up **fault tolerance** settings and specify where the rejected rows should go.
  
  - You can choose to redirect rows that fail during transformation or write to a **rejected rows output**.
  - In the sink transformation, enable **"Error row handling"** and specify the **sink** where rejected rows will be written (this could be a separate database table, a file in Azure Blob Storage, etc.).

#### Example Setup for Rejected Rows:

```text
Data Flow -> Sink -> Error Handling -> Redirect rows to a different sink or file
```

### 2. **Store Rejected Rows**
Once you capture the rejected rows, you can store them in a location such as:
- **Azure Blob Storage** (e.g., as CSV or JSON files)
- **Azure SQL Database** or **Azure Data Lake**
- **Cosmos DB** (for unstructured data)

Example of capturing rejected rows to **Blob Storage**:

1. In the **Data Flow Sink**, configure the sink to write to Blob Storage.
2. Redirect the rejected rows to a separate file for future reference.

### 3. **Send Notification of Rejected Rows**
After capturing the rejected rows, you can use one of the following methods to send notifications with the details of the rejected rows.

#### Option 1: Using **Azure Logic Apps** for Notifications
1. **Azure Logic Apps** can be triggered at the end of your pipeline to send notifications (e.g., via email) when there are rejected rows.
2. You can pass the location of the rejected rows or the rows themselves to Logic Apps via an **HTTP request** or a **custom output from your ADF pipeline**.

Here’s how to integrate **Logic Apps** for sending email notifications:
- Create a Logic App that triggers when your ADF pipeline completes.
- Use the **Email** connector to send the email.
- You can fetch the rejected rows from a storage location or include them as an attachment.
  
#### Logic App Workflow:
- **Trigger**: ADF pipeline completes.
- **Condition**: Check if rejected rows exist (e.g., from an output file).
- **Action**: Send an email with a message like:
  ```text
  Subject: Rejected Rows in ADF Pipeline Execution

  Message: The following rows were rejected:
  Row 1: {Row data}
  Row 2: {Row data}
  ```

#### Option 2: Using **Azure Functions** for Notifications
- Create an **Azure Function** to monitor for the rejected rows file or database entries.
- Use this function to send an email notification when rejected rows are detected.
- This Azure Function can be triggered directly from your ADF pipeline or scheduled to run periodically to check for rejected data.

Example of integrating Azure Functions:
- **Trigger**: ADF pipeline triggers the Azure Function.
- **Logic**: Fetch the rejected rows (e.g., from Blob Storage).
- **Notification**: Send the rejected rows in an email via SMTP or other services (e.g., SendGrid).

#### Example ADF Pipeline to Trigger Notification:
1. **Add an activity** at the end of the pipeline to trigger the notification process (e.g., via Logic Apps or Azure Function).
2. Pass the location or content of the rejected rows file to the notification service.
3. In the notification service (Logic Apps or Azure Function), format the rejected rows and send an email.

### 4. **Sending Notifications via Webhook Activity**
You can also use the **Web Activity** in ADF to trigger an external system (like Logic Apps or Functions) to send notifications. This activity can call a REST API that your notification service exposes.

- Add a **Web Activity** in your ADF pipeline to invoke a URL when rejected rows are detected.
- Configure the API to accept the location or content of the rejected rows.
  
### Steps to Implement:
1. Capture rejected rows using **Error Handling** in ADF Data Flow.
2. Store rejected rows in a suitable storage location (e.g., **Azure Blob Storage** or **SQL Database**).
3. Use **Azure Logic Apps** or **Azure Functions** to send notifications when rejected rows are found.
4. Integrate **Web Activity** or trigger a **Logic App** or **Function** directly from the pipeline to automate the notification process.

This method ensures you handle rejected rows efficiently while automating the notification process when an ADF pipeline fails or encounters data issues.

----------------------------------
#### QUE : how to check content of the error.csv using logic apps ? If any errored out rows present or not. 
https://github.com/Harsh24081990/azure/blob/main/logic_App_read_error_file.md
