To implement Slowly Changing Dimensions (SCD) in Azure Data Factory's Data Flow using the MD5 function for comparing old and new rows, follow these steps:

### Steps to Use MD5 in Azure Data Flow for SCD

1. **Create a Data Flow**:
   - In your Azure Data Factory, create a new Data Flow.

2. **Add Source Dataset**:
   - Add a source transformation that points to your source table (the new data).
   - Add another source transformation for your target table (the existing dimension table).

3. **Add Derived Column for MD5 Hash**:
   - After each source transformation, add a **Derived Column** transformation.
   - Create a new column (e.g., `RowHash`) in both source and target datasets that calculates the MD5 hash of the relevant columns you want to compare. Use the MD5 function as follows:
     ```sql
     md5(concat(column1, column2, column3))
     ```
   - Ensure you include all columns that are part of the dimension.

4. **Join the Source and Target**:
   - Add a **Join** transformation to join the source and target datasets based on the unique identifier (e.g., `ID`).
   - Ensure the join condition includes both the ID and any other criteria necessary for your SCD logic.

5. **Add Conditional Split**:
   - Use a **Conditional Split** transformation to categorize the rows based on your SCD logic:
     - **New Rows**: Rows from the source that do not exist in the target.
     - **Updated Rows**: Rows where the MD5 hashes from the source and target do not match.
     - **Unchanged Rows**: Rows where the MD5 hashes match.

Note: In the Conditions tab, you will define the expressions that determine how the rows are categorized (e.g., New Rows, Updated Rows, Unchanged Rows).

   Example conditions:
   - For **New Rows**:
     ```sql
     isNull(target.ID)
     ```
   - For **Updated Rows**:
     ```sql
     !isNull(target.ID) && (source.RowHash != target.RowHash)
     ```

6. **Handle New and Updated Rows**:
   - For new rows, direct them to an **Insert** transformation or sink to add them to the target table.
   - For updated rows, you might want to handle historical data. Typically, you would update the existing record (perhaps by setting an end date) and insert the new version as a new record. This may require an additional transformation to set the appropriate fields (like `EffectiveDate` and `EndDate`).

7. **Sink Transformation**:
   - Finally, add a **Sink** transformation to write the new and updated records to your target table.

8. **Publish and Test**:
   - Publish your Data Flow and run a test to ensure that the MD5 comparisons work correctly and that your SCD logic is implemented as intended.

### Example Logic Summary

- **New Rows**: Insert directly into the target table.
- **Updated Rows**: Update the existing row to mark it as historical, then insert the new version.
- **Unchanged Rows**: Do nothing.
