# Project Management
 
How this project is run. Contributor setup and coding instructions live in the [Contributor Guidelines](https://github.com/SOFTENG-310-Group-4/Project-A1-310-Group-4/blob/main/CONTRIBUTING.md); this page records the team's **process decisions**.
 
## Development workflow
 
1. **Fork and clone** the main repository. All work happens on your fork.
2. **Claim an issue** before you start.
3. **Create a feature branch** from `main` using our naming scheme (below). Never commit directly to `main`.
4. **Make your changes** on the feature branch in your local clone. If a change is large, use a feature flag and split it across multiple pull requests.
5. **Rebase often** onto the latest `upstream/main`, don't leave it until the end.
6. **Test**, run the full test suite, run the application, and confirm it behaves as expected. All new or modified code must come with tests.
7. **Open a pull request** against `main` on the upstream repository. The title must describe the change, not just the issue number. The body explains what changed and references the issue, e.g. `Fixes product search crash on empty query, closes #123`.
8. **Get a review.** At least one other team member must review and approve.
9. **Squash commits** and resolve any merge conflicts before merging.
10. **Merge** once approved.
### Branch naming scheme
 
Start with the issue label, then the title, separated by hyphens:
 
```
<label>/<short-description>
```
 
| Prefix | Used for |
|---|---|
| `feature/` | New features or functionalities |
| `bugfix/` | Fixing bugs in the code |
| `hotfix/` | Urgent patches, usually applied to production |
| `design/` | User interface or user experience updates |
| `refactor/` | Improving code structure without changing functionality |
| `test/` | Writing or improving automated tests |
| `doc/` | Documentation updates |
 
Example: `doc/documentation-setup`
 
## Issue coordination
 
- Every code or documentation contribution must be linked to an open issue. If no issue exists, create one first.
- **One open claimed issue per person at a time.** This stops issues being reserved but not worked on.
- If someone else has already claimed an issue, don't work on it, unless the issue is explicitly large enough for two people, in which case both contributors are recorded in the issue.
- All coordination happens in issue or pull request comments so it is visible and permanent.
- If you open an issue that someone else picks up, stay responsive to requests for more detail.
## Issue approval process
 
New issues (bug reports and feature requests) must be approved by the team **before anyone starts work on them**.
 
**Our process:** Issues are reviewed and approved as a group at the weekly Monday meetings.
 
Before approving, the reviewer checks that:
 
- a bug report is reproducible against the latest version
- a feature request fits the product scope agreed in the project proposal
- no duplicate issue already exists
- dependencies on other issues are flagged in a comment
If required information is missing, comment on the issue asking the submitter for details rather than approving it.
 
## Managing dependencies between issues
 
Before creating or starting an issue, scan the other open issues for technical dependencies. If you find one, record it as a comment on the issue:
 
- `Depends on #123`, this issue cannot be completed until #123 is merged.
- `Blocks #123`: #123 cannot proceed until this one is done.
Then coordinate directly in the issue comments with whoever owns the related work, and record the outcome of that coordination in the comments.
 
## Labels
 
Default GitHub labels are used as intended. Our additional custom labels:
 
| Label | Meaning |
|---|---|
| `A1` | Planned for the Assignment 1 release |
| `A2` | Deferred to the Assignment 2 iteration |
| `approved` | Issue has passed team approval and is ready to be claimed |
| `blocked` | Cannot proceed until a dependency is resolved |
| `frontend` | UI and user experience work |
| `backend` | Java application logic and data model |
| `security` | Raised by Snyk or otherwise security-related |
| `refactor` | Improving code structure without changing functionality |
| `test coverage` | Adding or improving automated tests |
 
## Code review expectations
 
Reviewers are expected to:
 
- pull the branch and **run the test suite**
- **run the application** and confirm the change behaves as described
- check the code is readable, commented where non-obvious, and consistent with the rest of the codebase
- check tests were added or updated for the change
- leave constructive comments, say what is wrong and suggest a direction
Bugs found in review are fixed on the same branch before the pull request is approved; a new issue is not needed for these. Do not merge until approval has been given.
 
Approval means submitting a review with the **Approve** option selected under **Files changed → Review changes**. A comment on a pull request is not an approval.
 
## Merge access
 
All team members have merge access. No pull request may be merged without an approving review from another team member.
 
## Releases
 
Releases follow semantic versioning principles. Each release includes release notes describing the features, fixes and known limitations it contains.
