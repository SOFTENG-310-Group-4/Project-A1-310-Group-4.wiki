The team is learning the required GitHub workflow during this project. Where we got something wrong, we record it here honestly, along with why it happened and what we changed so it doesn't happen again.
 
## Log

### 6th August 2026: Pull requests merged without a formal approving review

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
---
### 6th August 2026 - Issue closed accidentally when a pull request was merged

**What happened:** Issue was closed automatically when pull request was merged, even though the work described in the issue was not finished.

**Why:** The pull request referenced the issue using a closing keyword in its description. GitHub treats these keywords as an instruction to close the linked issue the moment the pull request merges into the default branch. The pull request only covered part of the issue, so the closure was premature.

**Impact:** The issue disappeared from the open list and the remaining work was briefly untracked. This was before coding stage, so no code was affected.

**Corrective action:**
1. Reopened documentation issue and added a comment recording why it was closed early and what work remains.
2. Agreed that closing keywords (`closes`, `fixes`, `resolves`) are only used when a pull request completes an issue in full. 
3. Agreed that large issues are split into smaller issues up front, so that each pull request maps to exactly one issue it can genuinely close.
---
### 7th August 2026 - Creator of pull request accidentally merged the request themselves

**What happened:** Tevita accidentally merged a pull request himself without the required approval from another team member.

**Why:** Miscommunication made the team workflow not understood by all team members. Also, the pull request status was not clearly communicated to the team, so other members were not aware that the pull request was up and ready for review and approval at the time.

**Impact:** The pull request was merged without following the agreed upon approval process. This briefly disrupted team coordination, as other members were never provided the opportunity to review the pull request prevent this mistake.

**Corrective action:**
1. Created a shared communication channel where team members post their pull requests whenever they create one, so others are aware when one is ready to be reviewed.
2. Team meeting to recall that the pull request owner must wait for another team member to review and approve their request before its merged. In addition, made it clear that the pull request creator should not merge their own requests.
