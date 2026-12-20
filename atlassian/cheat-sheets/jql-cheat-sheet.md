# Jira Query Language (JQL) Cheat Sheet

A reference guide for constructing advanced search queries in Jira using JQL.

## 🔍 Basic Syntax
JQL syntax is composed of: `field` + `operator` + `value` (e.g., `project = "SF" AND status = "In Progress"`).

## 🛠️ Common Operators
| Operator | Description | Example |
| :--- | :--- | :--- |
| `=` / `!=` | Equals / Does not equal | `assignee = currentUser()` |
| `IN` / `NOT IN` | Matches any value in a list | `status IN ("Open", "Reopened", "In Progress")` |
| `~` / `!~` | Contains / Does not contain text | `summary ~ "LWC component"` |
| `IS` / `IS NOT` | Checks for null or empty values | `resolution IS EMPTY` |

## 💡 Practical JQL Recipes

### Find tickets assigned to you that are not completed:
```sql
assignee = currentUser() AND status NOT IN ("Done", "Closed", "Resolved") ORDER BY updated DESC
```

### Find all bugs created in the last 7 days:
```sql
project = "SF" AND issuetype = Bug AND created >= -7d
```

### Find tickets in a specific Epic:
```sql
"Epic Link" = SF-123 OR parent = SF-123
```

### Find items updated since your last login:
```sql
updated > lastLogin() AND assignee = currentUser()
```
