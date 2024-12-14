## create CSV files from excel sheet tabs, using ADF ?

https://www.youtube.com/watch?v=c5vvXRb52J0
- filename abc.xlsx have 2 tabs (worksheets) named -- a,b
1. Create a LS pointing to ADLS service where file is present. and use this LS to create the dataset.
2. Create dataset named DS_Excel. 
DS type --> ADLS Gen2 Format = Excel
3. **Worksheet mode**, we have 2 options "Name" and "Index"
--select "**index**" so that we can provice the index as 0,1 etc. for all the worksheets in a loop and once the sheets are over the copy will fail then we can come out of the loop. 
For Ex. in our case copy will work for index 0 and 1 as there are only two sheets and copy will fail for the index 2.
4. Now to make the index dynamic edit the index. and create New parameter for the DS named "sheetIndex" and use this parameter in "Add dynamic contenet of the "Sheet index" Ex. @dataset().sheetIndex

5. Create a Pipeline.
Add few pipeline variables in this pipeline. 
--counter (to send the counts to sheetIndex parameter. (keep default value 0 ) (string type)
--tempCounter to increse the counter value. (string type)
--IsError to see if the 
activity is failed. (bool type)

6. Crease **"Until" activity** to perform the loop.
--Use **"SetVariable" activity** inside Until activity. here in Variables section, Set the 
tempCounter variable value to 'Counter' + 1 
(use @add function in pipeline expression builder)

7. use **"Copy" activity** inside Until activity. 
- select the source dataset.
- in SheetIndex give Variable "Counter"

8. Add another **"setVariable" activity** in the pipeline and set a value for the "Counter" variable as "tempCounter"

Now in the first iteration, counter value will be 0 and tempCounter is 1. 
and in the second set variable activity the counter value will be set as 1. 

Now in the second loop counter value will be 1 and tempCounter will become 2 and so on...

Now in the third iteration counter will become 2 and no sheet will be there so the copy wil fail..

9. Add another **set variable activity** connecting with the Failed link of copy activity..
Set IsError = @bool(1) so IsError will become True if the copy fails. 

10 . In the loop (Until activity) in settings tab we need to give "Expression" . once the Expresion becomes "Ture" the loop will end. Set the Expression to the variable "isError" 

11. Create a target LS and DS and give filename dynamically using **`Filename_@{variables('counter')}.csv`**

**Note**: At the end of pipeline run the status of the pipeline will show as Failed because the last iteration of the loop will be failed.. 
To avoid showing the pipeline status as Failed, we can add one dummy Wait activity after "until" in the pipeline which will be success so the overall status of the pipeline will come as success. 

-----------------------------------------------------------------

# Simple way

https://www.youtube.com/watch?v=ikM-MXcdJjk

1. Create a source DS of type Excel. In source DS, choose '**Worksheet mode**' as "**Name**"
- we need to pass the Sheet name dynamically.
- create a DS parameter named ds_param_sheetname
- In Connection tab Edit the Sheet name to add dynamic content and give --> **@dataset().ds_param_sheetname**

2. Similarly create target DS of CSV type.
- create a DS param named ds_param_filename
- In connection tab give filename (add dynamic content) as --> **@concat(dataset().dspparam_filename.'.csv')**

3. Create a pipeline.
- add "For Each" activity --> Settings tab --> Items* --> add dynamic content --> give array of elements which is our sheet names. 
Ex. @createArray('sheet1', 'sheet2')

4. Now add a "copy" activity inside 'For Each"
 - In Source tab, add Source', Source dataset.
and in Dataset properties, select **ds_param_sheetname as @item()**
- In Sink tab --> dataset properties, select **ds_param_filenname as @item()**

Note : we can also maintain the sheetnames in a separate file or table and take a lookup on that file and iterate over items.
- But the easiest way is to mention the sheet names directly inside for Each activity **CreateArray** Function.
