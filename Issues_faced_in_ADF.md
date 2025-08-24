## What are the day to day issues you face while working as a data engineer using Azure data factory ? explain 5 issues you have faced so far ?
While working as a data engineering lead, mostly I had to work with creating the pipelines and reviewing the pipelines created by team members and do the performace optimization whereever possible.  

# Example 1: 
Once I faced a performance issue with a data pipeline in Azure Data Factory (ADF) that involved loading a large dataset from an Azure Blob Storage into a SQL Database. The pipeline was taking significantly longer than expected to complete. Here’s how I approached the problem:

### Step 1: Identify the Bottleneck
- **Observation**: The pipeline was taking over 4 hours to process 10 million rows.
- **Initial Investigation**: I checked the ADF monitoring dashboard and noticed that the copy activity was showing a low throughput of about 500 rows per second.

### Step 2: Analyze the Source and Sink
- **Source Data**: The data was stored in a Parquet format in Azure Blob Storage, which is usually efficient for reading.
- **Sink Database**: The target was an Azure SQL Database. I checked the database performance metrics and found that it was not under heavy load and had sufficient DTUs available

### what is DTU ?
- [DTU stands for Database Transaction Unit. It is a performance metric used by Azure SQL Database to represent the amount of resources (CPU, memory, and I/O) allocated to your database.
- DTUs combine CPU, memory, and read/write rates into a single unit, simplifying resource management and performance monitoring.
  ### how to know if more DTU are needed or current allocation is good ?
- CPU Utilization: Monitor the CPU percentage. Consistently high CPU usage (e.g., above 80%) may indicate that you need more DTUs.
DTU Consumption: Check the DTU consumption metric to see how much of your allocated DTUs are being used.
Memory Usage: High memory utilization can also signal a need for more DTUs.
I/O Latency: Look at the read and write latency. Increased latency may suggest I/O bottlenecks.

### Step 3: Check Pipeline Configuration
- **Data Movement**: I reviewed the configuration of the copy activity. It was set to a single copy parallelism, which limits the pipeline to only one concurrent copy.
- **Resolution**: I increased the parallel copy option to 4, allowing multiple concurrent connections to the source and sink.
- in short
- **Degree of copy parallesism** : changed it from 1 to 4
- M**aximum Data Integraion Unit (DIU)**: changed in from 2 to 'Auto'

### Step 4: Optimize Data Flow
- **Partitioning**: I split the dataset based on a date column, which allowed for smaller, more manageable chunks of data to be processed.
- **Resolution**: This change meant that instead of processing 10 million rows in one go, I processed 5 partitions of 2 million rows each, allowing for better parallelism.

### Step 5: Testing and Validation
- **Testing**: After implementing these changes, I ran the pipeline again.
- **Results**: The new configuration reduced the processing time to about 1 hour and 30 minutes, improving the throughput to approximately 1,200 rows per second.

### Step 6: Monitor and Fine-Tune
- **Continuous Monitoring**: After deployment, I monitored the pipeline execution closely over the next week.
- **Further Adjustments**: I continued to fine-tune the copy settings and experimented with batch sizes, eventually settling on a batch size of 10,000 rows, which further optimized performance without overwhelming the SQL Database.

### Final Outcome
- **Overall Improvement**: The combination of increasing parallelism, partitioning the data, and optimizing batch sizes led to a significant improvement in performance. The pipeline now runs consistently within 1.5 hours, achieving better resource utilization and cost-effectiveness.

--------------------------------------------------------------------------------------------------------------------

# Example 2:
Sure! Here’s a more concise version of the performance optimization example:

### Scenario: ETL Process for Sales Data

**Initial Challenge**: A pipeline processing 20 million sales records took 3 hours, running at 300 records per second.

### Action Items:

1. **Analyze Pipeline**: Identified slow transformations due to complex joins and aggregations.
  
2. **Staging Table**: Created a staging table in SQL Database to quickly load raw data.

3. **Incremental Loading**: Implemented incremental loading to process only new or modified records.

4. **Optimize Data Flows**:
   - Split the Data Flow into two steps: 
     1. Load data into the staging table.
     2. Perform transformations on the staging data.
   - Analyzed and simplified SQL execution plans to eliminate redundant joins.

5. **Testing**: 
   - Initial load: Reduced from 1 hour to 30 minutes.
   - Transformation step: Reduced to 40 minutes.

### Outcome:
Total execution time improved from 3 hours to 1 hour and 10 minutes, increasing throughput to about 5,000 records per second—an overall performance improvement of 63%.

-----------------------------------------------------------------------------------

# Example 3: (Have you used custom activity ?)
One of the source team was sending json file in incorrect format. not sure if how they were generating that file or may be doing some manualy updates on the file which was making it incorrect json. and our jobs were frequently failing alomost 5-6 time each month. 
I setup a generic json validtion pipeline using custom activity , I create a python file which was checking the json file and sending it to a JSON_OK folder if the file is valid and sending it to REJECTED folder otherwise. 
This saved a lot of job failur at our end. 

To validate a JSON file in Azure Data Lake Storage (ADLS) Gen2 and handle it accordingly using an Azure Data Factory (ADF) pipeline, follow the steps below, including a Python script and pipeline configuration details.

#### Step 1: Python Script to Validate JSON

Create a Python script named `validate_json.py` that checks if a file is a valid JSON format and moves it to the appropriate folder.

```python
import json
import os
from azure.storage.filedatalake import DataLakeServiceClient

def validate_json(file_path):
    try:
        with open(file_path, 'r') as file:
            json.load(file)
        return True
    except (ValueError, FileNotFoundError):
        return False

def move_file(service_client, source_path, destination_path):
    file_system_client = service_client.get_file_system_client(file_system="your-file-system-name")
    file_client = file_system_client.get_file_client(source_path)
    
    # Copy the file to the destination path
    destination_file_client = file_system_client.get_file_client(destination_path)
    destination_file_client.start_copy_from_url(file_client.url)
    
    # Delete the original file
    file_client.delete_file()

def main():
    # Set up Data Lake Service Client
    account_name = "<your_account_name>"
    credential = "<your_credential>"
    service_client = DataLakeServiceClient(account_url=f"https://{account_name}.dfs.core.windows.net", credential=credential)
    
    # Input file path from environment variable
    input_file = os.environ['INPUT_FILE']
    
    if validate_json(input_file):
        print("JSON is valid. Moving to JSON_OK folder.")
        json_ok_path = f"JSON_OK/{os.path.basename(input_file)}"
        move_file(service_client, input_file, json_ok_path)
    else:
        print("Invalid JSON. Moving to REJECTED folder.")
        rejected_path = f"REJECTED/{os.path.basename(input_file)}"
        move_file(service_client, input_file, rejected_path)

if __name__ == "__main__":
    main()
```

#### Step 2: Create an Azure Data Factory Pipeline

1. **Create a New Pipeline**: Go to Azure Data Factory and create a new pipeline named `pipe_validate_json`.

2. **Add a Custom Activity**:
   - Drag the **Custom Activity** onto the pipeline canvas.
   - Configure the Custom Activity:
     - **Batch Account**: Select your Azure Batch account.
     - **Command**: Specify the command to run your script. Assuming Python is available in your environment:
       ```
       python validate_json.py
       ```
     - **Resource Files**: Add `validate_json.py` as a resource file so it will be available when the activity runs.
     - **Environment Variables**: Add an environment variable called `INPUT_FILE` to specify the path of the JSON file in ADLS, e.g., `input-container/your_json_file.json`.

3. **Set Up Input and Output Datasets**:
   - Create datasets pointing to the source folder (where the JSON files are) and the output folders (`JSON_OK` and `REJECTED`).
   - Ensure that the Custom Activity can access these datasets.
------------------------------------------------------------------------------

# Example 4: 
in one of the caclulated field, suddenly one larger value started coming. the datatype was int for that column. 
In ADF monitor the error was not specific to the data type issue. which made us clueless. Then I did the POS by taking the rejected record and trying to load that manually in a similar type of columns . then we got to know that this is the isuse with the size of the data. 
we got the table modified and change it to bigint which resolved this frequent failure. 

cross Que : 
How you got the reject row ? how you send it to one perticuler folder ?
https://github.com/Harsh24081990/azure/blob/main/Error_Handling_ADF.md
Int col length:
https://github.com/Harsh24081990/azure/blob/main/SQL.md#create-table

-----------------------------------------------------------------------------------------------


