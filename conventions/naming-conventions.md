# Salesforce Naming Conventions

Consistent naming conventions ensure clarity, prevent namespace clashes, and improve long-term maintainability of Salesforce orgs.

---

## 🎨 General Principles
*   **CamelCase**: Use `PascalCase` (UpperCamelCase) for classes, interfaces, and LWC components. Use `camelCase` (lowerCamelCase) for variables, properties, methods, and parameters.
*   **Snake_Case**: Use `snake_case` (or `SNAKE_CASE` for constants) for API names of custom fields, custom objects, custom metadata, and custom settings.
*   **Meaningful Prefixes/Suffixes**: Always include suffixes that identify the purpose of the component (e.g., `Test` for test classes, `Service` for service logic).

---

## 💻 Apex & Programmatic Naming

### Classes
*   **Format**: `PascalCase`
*   **Suffixes**:
    *   Triggers: `[ObjectName]Trigger`
    *   Trigger Handlers: `[ObjectName]TriggerHandler`
    *   Controllers (Visualforce / Aura / LWC): `[FeatureName]Controller`
    *   Services: `[FeatureName]Service`
    *   Selectors (SOQL queries): `[ObjectName]Selector`
    *   Batch Classes: `[FeatureName]Batch`
    *   Queueable Classes: `[FeatureName]Queueable`
    *   Test Classes: `[OriginalClassName]Test`

### Methods & Variables
*   **Format**: `camelCase`
*   **Constants**: `UPPER_SNAKE_CASE`
    *   *Example:* `public static final Integer MAX_RETRY_COUNT = 3;`

---

## ⚡ Lightning Web Components (LWC)

### Component Folders & Files
*   **Format**: `camelCase` (Salesforce requirements enforce lowerCamelCase for LWC components)
    *   *Example:* `accountDetailCard` (folder contains `accountDetailCard.js`, `accountDetailCard.html`, etc.)
*   **References in HTML (Kebab-case)**:
    *   *Example:* `<c-account-detail-card></c-account-detail-card>`

---

## ⚙️ Declarative Automations (Flows)

### Flows
*   **Format**: `PascalCase`
*   **Prefixes**:
    *   Record-Triggered Flow (Before Save): `RT_Before_[ObjectName]`
    *   Record-Triggered Flow (After Save): `RT_After_[ObjectName]`
    *   Screen Flow: `SF_[FeatureName]`
    *   Subflow/Autolaunched Flow: `AL_[FeatureName]`
*   **Example**: `RT_After_Opportunity_Create_Tasks`

---

## 🗄️ Database & Schema Naming

### Custom Objects
*   **Format**: `PascalCase` (resulting in `PascalCase__c` API names)
*   **Plural Label**: Keep standard Salesforce pluralization rules.
*   **Example Label**: `Project Milestone` -> API Name: `Project_Milestone__c`

### Custom Fields
*   **Format**: `PascalCase` (resulting in `PascalCase__c` API names)
*   **Avoid Redundancy**: Do not repeat the object name in the field name.
    *   *Incorrect:* `Project_Milestone__c.Project_Milestone_Due_Date__c`
    *   *Correct:* `Project_Milestone__c.Due_Date__c`
