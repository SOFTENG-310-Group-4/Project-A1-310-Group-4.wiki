The team is learning the required GitHub workflow during this project. Where we got something wrong, we record it here honestly, along with why it happened and what we changed so it doesn't happen again.
 
## Log
 
### 5 August 2026: Pull requests merged without a formal approving review

**What happened:** Two pull requests were merged after a team member left a comment on them, but without an approving review being submitted through GitHub's review interface.

**Why:** Two causes combined. First, a misconception that commenting on a pull request was equivalent to approving it, the team did not realise that "Approve" is a distinct action under **Files changed → Review changes**, and that a comment carries no approval status. Second, not all members had permissions that allowed them to complete a review and merge, so the review step was worked around rather than completed.

**Impact:** No harm to the codebase, both changes had been read by another member and were correct, but the prescribed review workflow was not followed and the approvals are not recorded in the pull request history.

**Corrective action:**
1. Repository permissions were raised so that every member can submit reviews and merge once approval is given.
2. Clarified at the Week 3 meeting that approval means submitting a review with the **Approve** option selected; a comment alone is not approval.
 
Things the team agreed to be careful about, based on the workflow requirements:
 
- Don't commit directly to `main`, always branch from `main` on your fork.
- Don't start work on an issue before it has been approved and you have claimed it.
- Don't open a pull request without an associated issue.
- Don't merge your own pull request without another member's approving review.
- Don't title a pull request with just an issue number, describe the actual change.
- Squash commits and resolve conflicts before merging, not after.
- Rebase onto `upstream/main` regularly rather than at the end of a long running branch.
- Only one claimed open issue per person at a time.