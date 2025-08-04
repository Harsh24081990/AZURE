## 🔐 How to Restrict Access to Azure Portal Services Using RBAC and Microsoft Entra ID

To control who can access what in your Azure environment, you can use:

- ✅ **Azure Role-Based Access Control (RBAC)**
- ✅ **Microsoft Entra ID** (formerly Azure Active Directory)

---

### 🔸 1. **Use Azure Role-Based Access Control (RBAC)**

RBAC lets you **assign permissions** to users, groups, or apps at different scopes (subscription, resource group, resource).

#### 🚀 Steps to Implement RBAC:

1. Go to the **Azure portal**.
2. Navigate to the **resource** (e.g., subscription, resource group, VM, etc.).
3. Click **Access control (IAM)**.
4. Click **+ Add > Add role assignment**.
5. Select the appropriate **role** (e.g., Reader, Contributor, Owner).
6. Choose the **user, group, or service principal**.
7. Click **Save**.

#### 📌 Common Roles:
- **Reader** – Can view resources but can't make changes.
- **Contributor** – Can make changes but not assign roles.
- **Owner** – Full access, including role assignment.
- **Custom Role** – Tailored permissions using JSON-based role definitions.

---

### 🔸 2. **Use Microsoft Entra ID (formerly Azure AD)**

Microsoft Entra ID helps manage **identities** and **access control policies** across your Azure resources.

#### 👥 User and Group Management:
- Create users and organize them into **groups** for easier access control.
- Assign roles to groups instead of individuals for simplified management.

#### 🛡️ Conditional Access Policies:
- Add extra security based on **conditions** like user location, device status, sign-in risk, etc.

##### 📍 To configure:
1. Go to **Microsoft Entra ID** > **Protection** > **Conditional Access**
2. Create a new policy
3. Define conditions (users, apps, conditions)
4. Set controls (require MFA, block access, etc.)

---

### 🔸 3. **Use Resource Locks (Optional for Critical Resources)**

Resource locks prevent accidental deletion or updates.

#### 📌 Steps:
1. Go to your **resource or resource group**
2. Select **Locks** under Settings
3. Click **+ Add**
4. Choose type: `ReadOnly` or `CanNotDelete`
5. Save the lock

---

### 🔸 4. **Monitor and Audit Access**

Tracking access is key for governance.

#### 🛠 Tools:
- **Azure Monitor** – Logs, metrics, and alerts
- **Microsoft Entra Sign-In Logs** – See who accessed what and when
- **Azure Activity Logs** – See actions performed on resources

Set up **alerts** for:
- Unauthorized access attempts
- Role changes
- Resource deletions

---

## ✅ Conclusion

To manage access in Azure:
- Use **RBAC** for permission control
- Use **Microsoft Entra ID** for identity management and conditional access
- Apply **resource locks** to protect critical assets
- Monitor everything via logs and alerts

🔒 This layered approach ensures security, compliance, and least-privilege access.

---
