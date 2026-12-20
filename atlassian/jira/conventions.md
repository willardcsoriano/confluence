# Jira Naming Conventions & Project Standards

This reference guides the naming conventions, issue types, and workflow standards used across Jira projects.

## 🗂️ Issue Types
Use the following issue types consistently to organize work:
- **Epic**: A large body of work that can be broken down into stories. Epics should be named with the format: `[Component/Feature] Short Name` (e.g., `[Auth] Single Sign-On`).
- **Story**: User-centric features or requirements. Format: "As a [role], I want to [action] so that [benefit]".
- **Task**: Tech debt, research, setup, or other non-user-facing items.
- **Bug**: An error or flaw in existing functionality. Title should follow: `[Area] Issue description` (e.g., `[Checkout] Payment button is disabled for guest users`).
- **Sub-task**: Technical steps required to complete a Story/Task.

## 🏷️ Ticket Title Conventions
Keep titles concise and action-oriented:
*   **Feature/Task**: `[Module/Component] Action Verb + Subject`
    *   *Example*: `[LWC] Refactor account detail page layout`
*   **Bugs**: `[Component] Description of failure under condition`
    *   *Example*: `[LWC] Contact list fails to load on mobile portrait view`

## 🏷️ Component & Label Naming
- **Components**: Pre-defined modules set by the project administrator (e.g., `Backend-API`, `Frontend-LWC`, `Billing`). Always assign a component if applicable.
- **Labels**: Ad-hoc tags for temporary grouping (e.g., `technical-debt`, `incident-ref`, `q3-goal`). Use lowercase hyphenated text (`kebab-case`).
