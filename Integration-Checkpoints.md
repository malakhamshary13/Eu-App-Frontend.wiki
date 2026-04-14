# Integration Checkpoints

Integration checkpoints are scheduled moments in the development process where completed feature branches are merged into the shared development branch and the full system is tested together.

The goal is to ensure that frontend and backend work correctly when combined, not only in isolation.

---

# Purpose

Integration checkpoints are used to:

- Ensure frontend and backend integration works correctly
- Detect bugs early instead of at the end of the project
- Keep the develop branch stable and functional
- Prevent large merge conflicts at the final stage
- Align all team members on the current system state

---

# When They Happen

Integration checkpoints are held:

- Every 2–3 days during active development, OR
- At the end of each Jira sprint milestone

---

# Process Steps

## 1. Freeze Feature Development
All team members stop starting new features and focus on completing current work.

Only bug fixes are allowed during this period.

---

## 2. Sync Develop Branch
Each developer updates their local environment:

```bash
git checkout develop
git pull origin develop
---
## 3. Merge Completed Features

All finished feature branches are merged into the develop branch via Pull Requests.

Each merge must:

Be approved through code review
Follow Jira naming conventions (EU-XX)
Pass basic testing

---
## 4. Resolve Merge Conflicts

If conflicts occur, they must be resolved collaboratively before continuing.

No feature is merged with unresolved conflicts.


---
## 5. Full System Testing

After merging, the system is tested end-to-end:

Backend APIs are tested
Frontend screens are tested
API integration between frontend and backend is verified

---
## 6. Bug Fixing (if needed)

Any issues discovered are fixed immediately using bug branches and re-merged into develop.

---

## 7. Team Sync

A short 10–15 minute meeting is held to:

Review what was merged
Identify issues or blockers
Confirm system stability
Plan next sprint work