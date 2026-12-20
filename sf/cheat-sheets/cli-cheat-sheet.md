# Salesforce CLI (`sf`) Cheat Sheet

Quick-reference guide for commonly used Salesforce CLI (`sf`) commands.

---

## 🔐 Authentication & Org Management

### Log In to an Org (OAuth Web Flow)
*   **Developer Edition / Production / Sandbox:**
    ```bash
    sf org login web --instance-url https://login.salesforce.com --alias my-dev-org
    ```
*   **Sandbox:**
    ```bash
    sf org login web --instance-url https://test.salesforce.com --alias my-sandbox-org
    ```

### Set Default Orgs
*   **Default Target Org (for metadata deployment/retrieval):**
    ```bash
    sf config set target-org my-dev-org
    ```
*   **Default Dev Hub (for scratch org creation):**
    ```bash
    sf config set target-dev-hub my-devhub-org
    ```

### List Orgs
List all authorized developer, sandbox, scratch, and Dev Hub orgs:
```bash
sf org list
```

### Log Out of an Org
```bash
sf org logout --target-org my-dev-org
```

---

## 🏗️ Project & Metadata Operations

### Generate a New Project
```bash
sf project generate --name my-project-name --manifest
```

### Deploy Source to Org
*   **Deploy all changes to default org:**
    ```bash
    sf project deploy start
    ```
*   **Deploy a specific file/directory:**
    ```bash
    sf project deploy start --source-dir force-app/main/default/classes/MyClass.cls
    ```
*   **Deploy using manifest (package.xml):**
    ```bash
    sf project deploy start --manifest manifest/package.xml
    ```

### Retrieve Source from Org
*   **Retrieve all changes from default org:**
    ```bash
    sf project retrieve start
    ```
*   **Retrieve using manifest (package.xml):**
    ```bash
    sf project retrieve start --manifest manifest/package.xml
    ```

---

## 🧪 Testing & Execution

### Run Apex Tests
*   **Run all tests in the default org:**
    ```bash
    sf apex run test --result-format human
    ```
*   **Run a specific test class:**
    ```bash
    sf apex run test --class-names MyClassTest --result-format human
    ```

### Run Anonymous Apex Script
Execute code blocks dynamically without saving them to the org:
```bash
sf apex run --file scripts/apex/hello.apex
```

### Run SOQL Queries
Query data directly from the command line:
```bash
sf data query --query "SELECT Id, Name FROM Account LIMIT 10"
```

---

## 🛠️ Scratch Org Operations

### Create a Scratch Org
```bash
sf org create scratch --definition-file config/project-scratch-def.json --alias my-scratch-org --set-default
```

### Open an Org in Browser
Launch the default browser and auto-login to the specified org:
```bash
sf org open --target-org my-scratch-org
```

### Delete a Scratch Org
```bash
sf org delete scratch --target-org my-scratch-org
```
