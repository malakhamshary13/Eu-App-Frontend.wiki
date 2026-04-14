# Branching & Git Workflow

We use a feature-branch workflow:

## Main Branches
- main → production-ready code
- develop → integration branch

## Feature Branches
- feature/EU-XX-description

## Workflow
1. Create feature branch from develop
2. Work on feature
3. Commit using Jira ID (EU-XX)
4. Open Pull Request to develop
5. Code review required before merge
6. Merge into develop
7. Release to main after approval

## Rules
- No direct commits to main or develop
- All changes go through Pull Requests