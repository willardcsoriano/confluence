# GitHub CLI (`gh`) Cheat Sheet

Quick reference guide for utilizing the official GitHub Command Line Interface (`gh`).

## 🔑 Authentication
- Login to GitHub account: `gh auth login`
- Check authentication status: `gh auth status`
- Log out: `gh auth logout`

## 📁 Repository Operations
- Clone a repository: `gh repo clone <owner>/<repo>`
- Create a new repository: `gh repo create <name> --public/--private`
- View repository details: `gh repo view`
- Fork a repository: `gh repo fork`

## 🔀 Pull Requests
- List pull requests: `gh pr list`
- View status of local branch PR: `gh pr status`
- Create a Pull Request: `gh pr create --title "<title>" --body "<body>"`
- Checkout a PR locally: `gh pr checkout <pr-number>`
- Merge a Pull Request: `gh pr merge <pr-number> --squash`
- Approve a Pull Request: `gh pr review <pr-number> --approve -m "<comment>"`

## 🐛 Issues
- List issues: `gh issue list`
- Create an issue: `gh issue create --title "<title>" --body "<body>"`
- View a specific issue: `gh issue view <issue-number>`
- Close an issue: `gh issue close <issue-number>`

## 🤖 GitHub Actions
- List active runs: `gh run list`
- View a run: `gh run view <run-id>`
- Trigger a workflow: `gh workflow run <workflow-name>`
