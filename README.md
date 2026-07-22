# Salesforce Standards, Conventions & Artifacts Reference (KB)

Welcome to your central knowledge base and reference repository for Salesforce development, architecture, standards, and artifacts. This repository is structured to organize everything you need to build high-quality, scalable, and maintainable solutions on the Salesforce platform.

## 🗂️ Knowledge Base Structure

```text
salesforce-docs/
├── architecture/         # System design, data modeling, integration, and security
├── development/          # Coding standards for Apex, LWC, Flow, and Visualforce
├── devops/               # Git branching, scratch org definitions, and CI/CD pipelines
├── conventions/          # Naming conventions, testing guidelines, and linting rules
├── cheat-sheets/         # Quick command references, SOQL queries, and scripts
└── templates/            # Boilerplate configurations, scratch-org defs, and packages
```

---

## 📌 Sections Overview

### 1. 🏗️ [Architecture](./architecture/)
*Guidelines and patterns for core Salesforce architecture:*
*   **Data Modeling**: Rules for object relationships, indexing, sharing rules, and schema design.
*   **Integration Patterns**: Guidelines for REST, SOAP, Pub/Sub API, Event-Driven Architecture, and CDC.
*   **Security & Identity**: Session management, OAuth flows, Field-Level Security (FLS), and sharing settings.

### 2. 💻 [Development Standards](./development/)
*Best practices for programmatic and declarative customization:*
*   **Apex**: Trigger frameworks (e.g., Domain-Selector patterns), async Apex (Queueable, Batch, Scheduled), and Exception Handling.
*   **Lightning Web Components (LWC)**: Folder structures, styling guidelines, state management (LDS, Wire service), and LWC security (LWS).
*   **Declarative vs. Programmatic**: Decision frameworks on when to use Flows vs. Apex.

### 3. ♾️ [DevOps & Release Management](./devops/)
*Environments, package strategies, and delivery pipelines:*
*   **Scratch Orgs & Sandboxes**: Definitions, configuration files, and data seeding strategies.
*   **Git & Branching**: Gitflow conventions, pull request templates, and merge conflict resolution.
*   **Package-Based Development**: Managing unlocked packages (`sfdx-project.json` configurations).

### 4. 📐 [Naming Conventions](./conventions/)
*Systematic naming patterns to maintain consistency across orgs:*
*   **Metadata**: Objects, fields, validation rules, record types, and page layouts.
*   **Code & Automation**: Apex classes, triggers, LWC components, and Flows.

### 5. ⚡ [Cheat Sheets & Scripts](./cheat-sheets/)
*Useful commands and scripts for daily development:*
*   **Salesforce CLI (`sf`)**: Authentication, org management, metadata deployment, and data imports.
*   **SOQL/SOSL**: Optimizing queries, querying parent/child relationships, and search syntax.
*   **Apex Snippets**: Commonly used helper methods, anonymous Apex scripts.

---

## 🚀 How to Use this Repository
1. **Contribute**: As you discover new best practices or learn new features, update the relevant directories with Markdown documentation or code snippets.
2. **Reuse**: Copy templates and configuration definitions directly into your sandbox/learning projects.
3. **Reference**: Keep this open alongside your IDE for quick access to CLI commands, SOQL recipes, and naming guidelines.
