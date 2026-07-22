# Confluence Documentation Standards & Hierarchies

This reference describes the structure, organization, and formatting standards for Confluence documentation spaces.

## 📁 Recommended Space Structure
Each team or project space should maintain a clear root hierarchy:
```text
[Team/Project Space Home]
├── 📁 00. Onboarding & Guides       # Guides for new hires and team members
├── 📁 01. Architecture & Design     # System design diagrams, data modeling, integrations
├── 📁 02. Meetings & Decisions      # Meeting notes and Decision logs (ADRs)
├── 📁 03. Runbooks & Operations    # Deployment instructions, debugging steps, troubleshooting
└── 📁 04. Archive                    # Deprecated pages (do not delete, move here)
```

## 📝 Page Naming Conventions
- **Page Titles**: Keep titles unique and descriptive. Include prefixes if necessary to distinguish in global search (e.g., `[Billing] REST API Specification` instead of just `REST API Specification`).
- **Meeting Notes**: Use `YYYY-MM-DD - [Topic/Meeting Name]` (e.g., `2026-07-22 - Salesforce Sprint Planning`).
- **Decision Logs (ADR)**: Use `ADR-XXX: [Decision Title]` (e.g., `ADR-004: Migrating from REST to Pub/Sub API`).

## ✍️ Formatting Best Practices
- **Macros**: Use Confluence's dynamic macros (e.g., **Table of Contents**, **Info/Warning panels**, **Code Block**) to improve page readability.
- **Labels**: Tag pages with relevant keywords (e.g., `onboarding`, `apex`, `deployment`) to make them discoverable.
- **Page Status**: Keep the page status updated (e.g., `Draft`, `In Review`, `Approved`, `Outdated`).
