# Git & GitHub Conventions

Guidelines for branching, commit messaging, and pull request workflows.

## 🌿 Branch Naming Conventions
Always prefix branch names with the type of work being done:
*   `feature/` - New feature implementation (e.g., `feature/add-oauth-flow`)
*   `bugfix/` - Fixes for existing issues (e.g., `bugfix/fix-checkout-validation`)
*   `hotfix/` - Immediate production patches (e.g., `hotfix/session-expiry-patch`)
*   `docs/` - Documentation-only changes (e.g., `docs/update-readme`)
*   `refactor/` - Code restructuring with no functional change (e.g., `refactor/trigger-handler`)

*Use all lowercase and separate words with hyphens (e.g., `feature/jira-workflow-setup`).*

## 💬 Commit Message Standard (Conventional Commits)
Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, etc.)
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `perf`: A code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools/libraries

### Examples:
- `feat(auth): add google sign-in option`
- `fix(lwc): resolve contact loading latency issues`
- `docs(readme): fix typo in development setup section`

## 🔀 Pull Request Process
1.  **Branch Off**: Create your feature branch from the latest `main`.
2.  **Commit Often**: Make atomic, focused commits with conventional names.
3.  **Open PR**: Open a draft PR early for visibility. Fill out the PR template completely.
4.  **Review**: Obtain at least one peer approval.
5.  **Merge**: Squash and merge your commits into `main` to maintain a clean history.
