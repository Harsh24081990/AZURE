In **Azure DevOps**, pipelines can be classified as:

---

### ✅ **1. Scripted Pipelines** *(Classic Pipelines)*

#### 📌 Meaning:

* Created via **GUI (visual designer)** using drag-and-drop tasks.
* Scripts and steps are configured manually per stage/job.

#### ⚙️ Characteristics:

* Stored as metadata in Azure DevOps (not in your repo).
* Difficult to version control and reuse.
* Good for **simple CI/CD** setups or teams unfamiliar with YAML.

---

### ✅ **2. Dynamic Pipelines** *(YAML Pipelines)*

#### 📌 Meaning:

* Defined using **YAML files** checked into your code repo.
* Support **templating, conditional logic, loops**, and reusable steps.

#### ⚙️ Characteristics:

* **Dynamic and configurable** (e.g., trigger pipelines based on branch, variable, or file).
* Fully **version-controlled** with the code.
* Better for **complex or scalable** CI/CD workflows.

---

### 🔁 Key Differences:

| Feature              | Scripted Pipeline | Dynamic Pipeline (YAML)      |
| -------------------- | ----------------- | ---------------------------- |
| UI-based             | ✅ Yes             | ❌ No (code-based)            |
| Version-controlled   | ❌ No              | ✅ Yes                        |
| Reusability          | ❌ Limited         | ✅ Via templates              |
| Flexibility          | ❌ Static          | ✅ Conditional, loops, params |
| Recommended for prod | ❌ No              | ✅ Yes                        |

---

