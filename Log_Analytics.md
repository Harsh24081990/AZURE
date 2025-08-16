### 🔹 What is Log Analytics ?

Log Analytics (part of **Azure Monitor**) is a service where ADF can send its **diagnostic logs** (pipeline runs, activity runs, trigger runs). It stores these logs in a **Log Analytics workspace** where you can query them using **Kusto Query Language (KQL)**.

---

### 🔹 Why is it used?

* To **centralize monitoring** of all ADF pipelines.
* To **troubleshoot failures** (see error messages, rows read/written, duration).
* To **analyze performance trends** (e.g., slowest pipelines).
* To **set up alerts & dashboards** in Azure Monitor / Power BI.

---

### 🔹 How is it used?

1. Create a **Log Analytics Workspace** in Azure.
   - In Azure Portal → Log Analytics Workspaces → Create new workspace.
3. Enable **Diagnostic settings**
   - Go to your Data Factory → Monitoring → Diagnostic Settings → Add diagnostic setting → Choose Send to Log Analytics and select your workspace.
5. Logs are stored in tables like:
   * `ADFPipelineRun`
   * `ADFActivityRun`
   * `ADFTriggerRun`
6. Query with **KQL**. Example:

   ```kusto
   ADFActivityRun
   | where Status_s == "Failed"
   | project PipelineName_s, ActivityName_s, Output
   ```
7. (Optional) Build dashboards or alerts in Azure Monitor.

---

✅ **In one line (for interviews):**
“Log Analytics in ADF is used to centralize and analyze pipeline run logs for monitoring, troubleshooting, performance tracking, and alerting by sending diagnostic logs to a Log Analytics workspace.”

---

