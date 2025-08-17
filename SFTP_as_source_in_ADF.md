### have you used SFTP as source dataset in ADF ? what IR you will use if source is SFTP ?

------------------------------
Here’s how you can frame this in an interview:

---

### **Q: Have you used SFTP as source dataset in ADF?**

👉 Suggested answer:
*"Yes, I’ve worked with SFTP as a source in ADF. We used the built-in **SFTP connector** in copy activity to pull files from the server into Data Lake. We parameterized host, folder path, and credentials (username + key or password) stored in Key Vault for security."*

---

### **Q: What Integration Runtime (IR) will you use if source is SFTP?**

* **If SFTP is public or accessible over internet** → Use **Azure Integration Runtime** (AutoResolve IR).
* **If SFTP is in private network (on-premises / behind firewall / VNet)** → Use **Self-Hosted Integration Runtime (SHIR)** installed on a VM that has network access to SFTP.

---

👉 **Interview-ready summary**:
*"If the SFTP server is internet-facing, ADF can connect using the default Azure IR. But if the SFTP is in a private/on-prem network, then I’d use a Self-Hosted IR, because only that can establish a secure connection from inside the network."*

---

Do you want me to also cover **how you’d automate daily SFTP ingestion (trigger, incremental, error handling)** — since that often comes as a follow-up?
